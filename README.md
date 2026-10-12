# rootless-stack / dns

**Needs:** nothing; set it up before the stacks.

A validating, fully recursive DNS resolver for the host: two
[unbound](https://nlnetlabs.nl/projects/unbound/) instances on
`127.0.0.10` and `127.0.0.20`, with systemd-resolved in front.  Every
lookup on the host goes through them (Podman pulls, the stacks), and
[mail](https://github.com/rootless-stack/mail) needs a validating resolver
for DANE.

Unlike the stacks, this one runs on the host, not in containers: the
host's own name resolution must not depend on a user's Podman setup, and
must be up before any user manager starts.

- **Two instances**, independent processes with their own caches:
  resolved fails over when one crashes or restarts.
- **No forwarder.**  unbound recurses from a local copy of the root zone
  and validates every answer with DNSSEC; no other party's resolver is
  trusted.
- **Hardened**: chrooted to `/var/lib/unbound`, runs as the `unbound` user,
  a sandboxed systemd unit, and answers loopback only.

## Setup

As root.  Install the packages and pick the distribution's root trust
anchor:

```sh
# Debian, Ubuntu
apt install unbound dns-root-data
systemctl mask --now unbound.service unbound-resolvconf.service
K=/usr/share/dns/root.key

# Fedora
dnf install unbound
K=/usr/share/dns-root-data/root.key
```

The distribution's own `unbound.service` stays off: it would compete for
the configuration, and on Debian its resolvconf hook points resolved at
`127.0.0.1`.

<!-- ci:install -->
```sh
git clone https://github.com/rootless-stack/dns /opt/rootless-stack/dns
R=/opt/rootless-stack/dns
install -d /var/lib/unbound/etc/rootless-dns/local.d
install -m 0644 $R/unbound/*.conf /var/lib/unbound/etc/rootless-dns/
# Seeded once; unbound keeps it current itself from then on.
[ -e /var/lib/unbound/rootless-dns.key ] ||
  install -o unbound -g unbound -m 0644 "$K" /var/lib/unbound/rootless-dns.key
install -m 0644 $R/systemd/rootless-dns@.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now rootless-dns@primary.service rootless-dns@secondary.service
install -D -m 0644 $R/resolved.conf.d/rootless-dns.conf /etc/systemd/resolved.conf.d/rootless-dns.conf
systemctl restart systemd-resolved
```

Without systemd-resolved, point `/etc/resolv.conf` at them instead:

```text
nameserver 127.0.0.10
nameserver 127.0.0.20
```

## Checking it

```sh
dig +dnssec ietf.org @127.0.0.10          # flags include "ad": validated
dig dnssec-failed.org @127.0.0.20         # SERVFAIL: a broken signature
dig dnssec-failed.org                     # SERVFAIL too: the host uses them
```

If the last one answers, the host still asks another resolver; see
`resolvectl status`.

## Using it from a stack

Containers on a bridge network resolve through Podman's DNS, which asks
the host.  A host-network container that needs the validated answers
themselves (the `ad` flag), like mail's Postfix for DANE, gets both
addresses as its nameservers; mail's `dns_resolvers` does that by default.

## Updating

Restart one instance at a time, so the host always has one:

```sh
git -C /opt/rootless-stack/dns pull
install -m 0644 /opt/rootless-stack/dns/unbound/*.conf /var/lib/unbound/etc/rootless-dns/
install -m 0644 /opt/rootless-stack/dns/systemd/rootless-dns@.service /etc/systemd/system/
systemctl daemon-reload
systemctl restart rootless-dns@primary.service && systemctl restart rootless-dns@secondary.service
```

Local changes go in `/var/lib/unbound/etc/rootless-dns/local.d/*.conf`,
which an update never touches.  Each file starts with its own clause:

```text
server:
    cache-min-ttl: 0
```
