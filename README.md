# SysAdminPE — The "Pro Enough" Guide to System Administration

A friendly, practical, zero-gatekeeping guide for the young engineer who suddenly "owns the servers."

## Files in This Repository

- **[`pro-enough-sysadmin-guide.md`](pro-enough-sysadmin-guide.md)** — Full Markdown source (with Mermaid diagrams, tables, and exercises).
- **[`pro-enough-sysadmin-guide.html`](pro-enough-sysadmin-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-sysadmin-guide.pdf`](pro-enough-sysadmin-guide.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: The Job and the Mindset** — What sysadmins actually do and how the role relates to DevOps and SRE, a 90-second history (operators → BOFH → DevOps → SRE), seven rules to live by, and setting up a safe lab (plus the legal lines).
2. **Part 2: The Core Duties on Linux** — Account lifecycle, `sudo` and SSH keys, LDAP/FreeIPA/SSO, patching strategy (`unattended-upgrades`, `dnf-automatic`, reboots, live patching), systemd units/overrides/timers, logs, storage (filesystems, `fstab`, LVM, RAID, SMART, quotas), backups with restic and restore drills, Prometheus/Grafana/Uptime Kuma, performance triage with the USE method, netplan/NetworkManager/DNS/chrony, hardening (SSH, firewalls, fail2ban, SELinux/AppArmor, auditd, CIS), Let's Encrypt certificates, and safe scheduled scripts.
3. **Part 3: Automation and Process** — Ansible inventory, playbooks, idempotence, templates, handlers, roles and Vault; runbooks, change management, inventory, incidents and blameless postmortems, and capacity planning.
4. **Part 4: Your First Month Owning a Small Company's Servers** — A running scenario: inventory, access cleanup, patching, backups with a tested restore, monitoring, an Ansible baseline for three servers, a certificate renewal, and an outage with its postmortem.
5. **Part 5: Beyond Linux, and the Long Game** — Windows Server and Active Directory basics with PowerShell, cloud administration (IAM, instances, cost, tagging), on-call life and burnout prevention, and a troubleshooting playbook (disk full, unreachable server, failed service, high load, time drift, expired certificate).
6. **Appendix A:** The "Pro Enough" SysAdmin Cheat Sheet, grouped by job.
7. **Appendix B:** A–Z Glossary.
8. **Appendix C:** Where to Learn More (books, docs, communities, YouTube, hands-on labs).

## Read It Online

The latest edition of this guide, and the rest of the series, is free at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Corrections and improvements are welcome. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-sysadmin-guide.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the details.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py ~/Claude/SysAdminPE/pro-enough-sysadmin-guide.md
```

Writes the `.html` and `.pdf` next to the `.md` (needs the headless Chromium the kit uses).

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
