# BIRD 1.6.8 Netlink RX Buffer Backport

On a busy router, Linux can send BIRD a burst of route and interface
notifications. BIRD 1.6.8 has no config knob for enlarging the receive buffer
of its asynchronous Netlink socket, so a short burst can end in `ENOBUFS` and a
later resync. This small backport adds that knob without changing the routing
policy or scan interval. The resulting binary identifies itself as
`1.6.8-6project`.

It is a practical bit of headroom, not a cure for every dropped notification:
the right value depends on the router, and normal BIRD/kernel monitoring still
matters.

The patch is based on the official BIRD 1.6.8 source archive:

- Archive: `bird-1.6.8.tar.gz`
- SHA-256: `6c61ab5d2ef59d2559a8735b8252b5a0238013b43e5fb8a96c5d9d06e7bc00b2`

## Behavior

- The option accepts `0` through `67108864` bytes (64 MiB).
- `0` leaves the kernel default in place when BIRD starts.
- If multiple enabled Kernel protocol instances specify a value, BIRD uses
  their maximum because the asynchronous Netlink socket is shared.
- BIRD applies the value using Linux `SO_RCVBUFFORCE`. The service therefore
  needs the capability required to override the system socket-buffer limit
  (normally `CAP_NET_ADMIN`). Failure is logged; it does not stop BIRD.
- A failed update is attempted again after a later configuration change.
- Clearing an already-applied override back to the kernel default requires a
  BIRD restart. Changing from one nonzero value to another is handled on
  reconfiguration.
- The option does not alter BIRD's kernel scan interval and cannot prevent
  every possible Netlink loss under arbitrary system load.

Example, inside each relevant `protocol kernel` block:

```bird
protocol kernel {
  netlink rx buffer 33554432;
  import none;
  export all;
}
```

Use an appropriate value for the host's memory budget and route-update rate;
32 MiB is an example, not a universal recommendation.

## Apply and build

Start from an unmodified BIRD 1.6.8 source tree. From its root:

```sh
patch --dry-run -p1 < ./bird-1.6.8-netlink-rx-buffer.patch
patch -p1 < ./bird-1.6.8-netlink-rx-buffer.patch
```

Then configure and build with the same options used for the target POP. For
example, a modern GCC may need `-fcommon` when building this legacy release:

```sh
CFLAGS='-O2 -fcommon' ./configure --enable-ipv6 --with-protocols=bgp,static,pipe,ospf,rip,bfd,mrt
make -j2
```

Do not use `make install` on a POP as the first deployment step. Build and
validate a staged binary, confirm its version and build options, back up the
currently installed binary and configuration, and deploy through the normal
POP maintenance/rollback procedure.

## Validation

Before rollout, run the built binary's config parser against a staging config:

```sh
bird -p -c /path/to/staging-bird.conf
```

Confirm the option appears only in Linux Kernel protocol configuration, inspect
`bird --version` reports `BIRD version 1.6.8-6project`, inspect startup logs for
`Cannot set netlink rx buffer`, and verify that existing
protocol states and route tables remain healthy. A source build and parser test
do not substitute for a staged POP canary.

The patch can be checked for applicability with:

```sh
git apply --check /path/to/bird-1.6.8-netlink-rx-buffer.patch
```

or `patch --dry-run -p1` from the BIRD source root.

## Rollback

Remove `netlink rx buffer ...;` from the staged configuration, validate the
configuration, and restore the previously backed-up BIRD binary using the
POP's normal rollback procedure. If an explicit buffer has already been
applied, restart the restored/previous BIRD process to return to the kernel's
default socket buffer. Do not roll back by blindly replacing a live executable.

This is a local backport, not an upstream BIRD release. Keep the source archive
hash and built-binary provenance with the router's deployment record.

## Compatibility and test coverage

This patch targets the unmodified Linux BIRD 1.6.8 source archive above. It is
not a universal patch for every POP or every BIRD release: first check the
running version and source provenance on each host. Do not apply this diff to
BIRD 2.x/3.x or to a vendor-modified tree without reviewing the differences;
some later upstream versions already provide the option.

The patch was applied from a clean 1.6.8 archive and built in both IPv4 and
IPv6 configurations: Debian 13/GCC 14.2 for IPv4, and Debian 12/GCC 12.2 for
IPv6. Parser checks accepted 0, 32 MiB and 64 MiB, and rejected negative,
over-limit and out-of-range values. An isolated runtime smoke test used
`import none; export none;`, so it did not install or export routes. The IPv6
binary was also checked against a real POP configuration before a controlled
restart; all eight BGP sessions returned to `Established`, the Kernel protocol
was `up`, and `ss` showed the expected Linux receive-buffer setting (Linux
reports the socket value doubled). No `SO_RCVBUFFORCE` failure was logged.

The older source emits compiler warnings in untouched Netlink route-attribute
and RIP authentication code. They are unrelated to the added lines; compare
warnings against the unpatched baseline rather than treating them as introduced
by this backport.
