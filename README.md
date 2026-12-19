# homelab-ansible-role-syslog

[![Lint](https://github.com/iamrobertyoung/homelab-ansible-role-syslog/actions/workflows/lint.yml/badge.svg)](https://github.com/iamrobertyoung/homelab-ansible-role-syslog/actions/workflows/lint.yml)
[![Release](https://github.com/iamrobertyoung/homelab-ansible-role-syslog/actions/workflows/release.yml/badge.svg)](https://github.com/iamrobertyoung/homelab-ansible-role-syslog/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Ansible role for configuring rsyslog to forward logs to one or more remote servers over TLS.

## Requirements

- Ansible >= 2.15
- Target: Ubuntu (focal, jammy, noble) or Debian (bullseye, bookworm)
- TLS certificates must be present on target hosts

## Role Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `syslog_destinations` | the in-cluster Loki receiver, see below | List of places to forward to. Each entry takes `host`, `port`, and optionally `framing`. |
| `syslog_fqdn` | **required** | Fully qualified domain name of the host (used for TLS certificate paths) |
| `syslog_relay_allowed_senders` | `[]` | IPv4 addresses or networks allowed to send UDP syslog to relay. The relay is off while this is empty. See [UDP relay](#udp-relay). |
| `syslog_relay_port` | `514` | UDP port the relay listens on. |

```yaml
syslog_destinations:
  - host: syslog.k8s.local.iamrobertyoung.co.uk
    port: 6514
    framing: octet-counted
```

### Upgrading from v1.x

**The default destination changed from Graylog to Loki in v2.0.0**, so bumping
this role's version *is* the cutover for a host. That is deliberate: it makes
migrating a repo a one-line change rather than two rollouts. Pin `v1.2.0` if a
host is not ready to move.

`syslog_graylog_url` and `syslog_graylog_port` are gone. Nothing set them — the
twelve consuming repos all took the default — so removing them silently changes
nothing rather than silently ignoring an override. To keep forwarding to
Graylog, name it in `syslog_destinations` explicitly.

### Multiple destinations

A list, because a host forwards to two places while a destination is being
replaced — you add the new one, confirm logs arrive, then remove the old.

```yaml
syslog_destinations:
  - host: logs.example.com
    port: 5140
  - host: syslog.example.com
    port: 6514
    framing: octet-counted
```

### `framing`

Omitted by default, which leaves rsyslog's own default: non-transparent
framing, where messages are delimited by newlines. Set it to `octet-counted`
for a receiver that asks for one — [RFC 6587](https://tools.ietf.org/html/rfc6587#section-3.4.1)
calls that the recommended method, and without it the receiver must wait for
the *next* message to know the current one has ended, so a quiet host's last
line sits in limbo until it says something else.

### UDP relay

For devices that can only send plain UDP syslog, such as network equipment, the host can relay their messages to every entry in `syslog_destinations` over the same TLS forwarding as its own logs. Set the IPv4 addresses or networks that may send:

```yaml
syslog_relay_allowed_senders:
  - 192.0.2.1
  - 198.51.100.0/24
syslog_relay_port: 514
```

Relayed messages go to the destinations and nowhere else: not to the host's local log files, and the host's own forwarding is unchanged. A message without a hostname, `<PRI>Mmm dd hh:mm:ss tag[pid]: msg`, arrives with the sender's address as its HOSTNAME and the tag as its APP-NAME; one with a hostname keeps it.

Each entry is a dotted-decimal IPv4 address, optionally with a prefix length from 1 to 32. The play fails before installing anything if the value is not a list or an entry is anything else, such as an empty string, a hostname or an IPv6 address, because rsyslog silently drops an entry it cannot use and accepts every sender once none are left. IPv6 is not supported, as the relay checks senders against numeric IPv4 ranges.

Turning the relay on has two daemon-wide effects:

- The sender list is the legacy `$AllowedSender UDP` directive, because imudp's own `AllowedSender` parameter needs rsyslog 8.2608.0, newer than any supported distribution ships. rsyslog combines every `$AllowedSender UDP` line into one list for all UDP inputs, so:
  - this role's senders may also send to any other UDP input on the host, and that input no longer accepts everyone if it had no list of its own;
  - senders listed for another UDP input are admitted by the relay's input too, but not relayed: the relay's ruleset forwards only messages whose source address is in `syslog_relay_allowed_senders`.
- DNS lookups of remote senders are turned off (`net.enableDNS="off"`), so a sender without a hostname is named by its address rather than its reverse lookup.

UDP source addresses can be spoofed, so restrict the port with a firewall as well. This role does not configure one.

## Usage

### Install via requirements.yml

```yaml
- src: git@github.com:iamrobertyoung/homelab-ansible-role-syslog.git
  scm: git
  version: main
  name: syslog
```

```bash
ansible-galaxy install -r requirements.yml
```

### Example Playbook

```yaml
- hosts: servers
  roles:
    - role: syslog
      vars:
        syslog_fqdn: "{{ inventory_hostname }}"
        syslog_destinations:
          - host: logs.example.com
            port: 5140
```

## What Gets Installed

- rsyslog with GnuTLS and RELP support
- `/etc/rsyslog.d/01-syslog-forward.conf`, forwarding all logs to every
  configured destination over TLS in RFC 5424 format, and the UDP relay when `syslog_relay_allowed_senders` is set
- Removal of `/etc/rsyslog.d/01-graylog.conf`, this role's previous
  single-destination file. rsyslog reads every file in `/etc/rsyslog.d`, so
  leaving it beside its replacement would forward every message twice.

Only `imjournal` is loaded, and `imudp` with the relay, because the distribution's own `rsyslog.conf` does
not. `imuxsock` is already loaded there, `mmjsonparse` is used by no rule, and
there is no `gtls` module at all — the GnuTLS netstream driver is
`lmnsd_gtls.so`, loaded on demand by `StreamDriver="gtls"`. This role asked
for all three for a long time, and each failure made `rsyslogd -N1` exit
non-zero, so a config check could not be used as a gate.

## TLS Requirements

The role expects the following certificate files to exist on the target host:
- CA certificate: `/etc/ssl/certs/ca-certificates.crt`
- Host certificate: `/etc/ssl/certs/<syslog_fqdn>.crt`
- Host private key: `/etc/ssl/private/<syslog_fqdn>.pem`

## License

MIT
