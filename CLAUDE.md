# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Ansible role (`syslog`) for configuring rsyslog to forward logs to one or more destinations over TLS on Ubuntu/Debian systems, and optionally to relay UDP syslog from allowed senders to the same destinations.

## Development Commands

### Linting
```bash
yamllint .                    # Lint all YAML files
ansible-lint                  # Lint Ansible code
pre-commit run --all-files    # Run all pre-commit hooks
```

### Testing with Molecule
```bash
molecule test                 # Run full test suite (create, converge, verify, destroy)
molecule converge             # Apply role to test container
molecule verify               # Run verification tests only
molecule login                # SSH into test container for debugging
molecule destroy              # Clean up test containers
```

### Tool Management
Uses `mise` for tool versions. Run `mise install` to set up, then `pip install -r requirements.txt` for Molecule.

## Role Structure

- `tasks/main.yml` - Validates the relay sender list, installs rsyslog packages and deploys configuration
- `handlers/main.yml` - Rsyslog restart handler (triggered by config changes)
- `defaults/main.yml` - Default variables (syslog_destinations, syslog_relay_allowed_senders, syslog_relay_port)
- `templates/syslog-forward.conf.j2` - Rsyslog configuration template for TLS forwarding and the optional UDP relay
- `molecule/default/` - Molecule test configuration and verification playbooks

## Required Variables

The `syslog_fqdn` variable must be provided - used for TLS certificate paths at `/etc/ssl/certs/<fqdn>.crt` and `/etc/ssl/private/<fqdn>.pem`.

## YAML Style

Line length max 120, truthy values must be `true`/`false` or `yes`/`no`, 1 space minimum after comments.
