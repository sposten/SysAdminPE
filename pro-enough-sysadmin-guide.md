# The "Pro Enough" Guide to System Administration

**By Sam Posten, ProEnough LLC** · [proenough.com](https://proenough.com) · Edition 1.0 (December 2026) · Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Welcome! Maybe it happened like this: the person who "did the servers" left, and on Monday your manager said, *"You know Linux, right? You own the servers now."* Or maybe you're a student who runs a homelab and keeps wondering what the grown-up version of that looks like. Either way, you've just been handed the keys to machines other people depend on, and nobody gave you a manual.

This is that manual. **System administration** is the job of keeping computers useful, safe and boring: the accounts are right, the patches are on, the disks aren't full, the backups actually restore, and when something breaks at 2 AM you know where to look. It is one of the least glamorous and most valuable jobs in tech, and the skills transfer to everything that came after it: DevOps, SRE, platform engineering and cloud work are all system administration with different tools and better marketing.

You don't need twenty years of war stories to do this well. You need to be **Pro Enough**: calm enough to read an error instead of panicking, organized enough to write down what you did, and disciplined enough to automate the second time you do anything. That's a learnable set of habits, and this guide teaches them along with the commands.

Here's the layout. **Part 1** explains the job, its history and the mindset that keeps you out of trouble. **Part 2** walks through the core duties on Linux one at a time: users, patching, services, logs, storage, backups, monitoring, networking, hardening and certificates. **Part 3** covers automation with Ansible and the "process" side that separates a hobbyist from a professional: runbooks, change management, incidents and capacity. **Part 4** is a hands-on running scenario, *your first month owning a small company's servers*, where everything comes together with real commands and configs. **Part 5** reaches beyond Linux to Windows Server, Active Directory and the cloud, then finishes with on-call life and a troubleshooting playbook. Three appendices give you a cheat sheet, a glossary and places to learn more.

This guide assumes you can already get around a Linux terminal: `cd`, `ls`, `sudo`, editing a file with `nano`, SSH-ing into a box. If that's shaky, read *The "Pro Enough" New User's Guide to Linux* first (its Sections 4–25 are the foundation everything here builds on). We'll point back to it instead of repeating it.

*Last updated: December 2026. Distribution versions, certificate lifetimes and cloud console details change often, so double-check anything version-specific against current official docs.*

---

## Part 1: The Job and the Mindset

### 1. So You Own the Servers Now: What Sysadmins Actually Do

Before you touch a single server, it helps to know what the job *is*, because "keep the servers running" is about as useful a job description as "keep the house nice." Here's the honest version.

A **system administrator** (sysadmin) is responsible for the **availability, security and correctness** of a set of computers and the services on them. In practice the work splits into three kinds of time:

- **Keeping the lights on (operations):** creating and removing accounts, applying patches, watching disk space, renewing certificates, checking backups, answering "why is this slow?" This is most of the job, and the best sysadmins make it nearly invisible.
- **Improving things (projects):** automating a chore you've done by hand three times, adding monitoring, migrating an old server, writing the runbook nobody wrote.
- **Firefighting (incidents):** something is down or broken *right now* and people are waiting.

A good week is mostly the first two. A bad month is mostly the third. A big part of getting better at this job is spending the first two kinds of time in a way that shrinks the third.

The duties themselves (identity, patching, services, logs, storage, backups, monitoring, performance, networking, security, automation and process) each get their own section in Parts 2 and 3.

#### Sysadmin vs. DevOps vs. SRE

You'll hear three job titles used almost interchangeably. They overlap a lot, but each has a center of gravity:

- **Sysadmin:** owns the machines and the services on them. Classic toolbelt: shell, SSH, package managers, config files, scripts, a monitoring system. Often the "only IT person" at a small company, which means also printers, Wi-Fi and laptops.
- **DevOps engineer:** DevOps started as a *culture* (developers and operations sharing responsibility instead of throwing code over a wall) and became a job title. A DevOps engineer usually focuses on the path from a developer's commit to production: CI/CD pipelines, infrastructure as code, containers. *(The Pro Enough Guide to DevSecOps goes deeper.)*
- **SRE (Site Reliability Engineer):** Google's name for "run operations like a software engineering problem." SREs write code to remove manual work, set explicit reliability targets (**SLOs**), and use **error budgets** to decide when to ship features and when to stop and fix reliability.

An analogy: if a company's infrastructure is a restaurant, the sysadmin keeps the kitchen equipment working and the health inspector happy, the DevOps engineer designs how dishes flow from the chef to the table, and the SRE measures how many orders arrive late and redesigns the kitchen when that number gets too high. In a small company, you are all three, and also the person who unclogs the sink.

> **Try It Yourself (5 mins):** Write down every machine and service you currently depend on, even if it's just a laptop, a home router and a cloud storage account. For each, answer: *who has admin access, when was it last updated, and is it backed up?* Congratulations, you've just done your first inventory and access review (Section 25 makes it a habit).

### 2. The 90-Second History: From Operators to SRE

Knowing where the job came from explains a lot of its habits, including some bad ones you'll want to avoid.

```mermaid
flowchart LR
    A["1960s-80s: Operators and Unix admins"] --> B["1990s: BOFH gatekeepers"]
    B --> C["2000s-2010s: Automation and DevOps"]
    C --> D["2016+: SRE and platform teams"]
```

1. **The operators (1960s–70s):** Mainframes filled rooms, and **computer operators** physically ran them: mounting tape reels, feeding punch cards, watching blinking consoles and following written procedures to the letter. The idea of the **runbook** (a written step-by-step procedure) comes straight from this era, and it's still one of the best ideas in the field.
2. **The Unix sysadmin (1980s–90s):** Unix machines spread to every university and office, and each site needed someone who understood users, disks, printers, mail and the network. The "purple book" (*UNIX System Administration Handbook*, first published in 1989) was their bible.
3. **The BOFH era (1990s):** The *Bastard Operator From Hell* was a long-running humor column about a sysadmin who torments users for fun. It's funny because it was a little true: admins became gatekeepers, "No" was the default answer, and users were treated as the problem. The lasting lesson is what *not* to be. A sysadmin who makes people afraid to ask for help gets fewer warnings and worse outages.
4. **Automation and virtualization (2000s):** VMware turned one physical server into many, and hand-configuring hundreds of machines stopped scaling. **Configuration management** tools (CFEngine, then Puppet and Chef) let admins describe a server's desired state in code.
5. **DevOps (2009 onward):** The DevOps movement, kicked off at the first DevOpsDays conference in Belgium in 2009, attacked the wall between "devs who ship" and "ops who keep it stable." Ansible (2012) made automation approachable with plain YAML over SSH. AWS made servers something you rent by the hour with an API call.
6. **SRE (mainstream from 2016):** Google had used Site Reliability Engineering internally for over a decade, and its 2016 book *Site Reliability Engineering* made the ideas public: error budgets, **blameless postmortems**, toil reduction, SLOs. Containers and Kubernetes changed what a "server" even is.
7. **Today:** Many companies have **platform teams** that build internal tooling so developers can deploy without filing tickets. But under every platform there are still Linux machines, disks, certificates and backups. Someone has to understand them. That's you.

> **Try It Yourself (2 mins):** Run `uptime` and `last reboot | head -5` on any Linux machine you have. How long has it been running, and when was it last rebooted? In the operator era, uptime was a point of pride. Today, a very long uptime often means *missed kernel patches*. Hold that thought for Section 8.

### 3. The Sysadmin Mindset: Seven Rules to Live By

Commands change every few years. These habits haven't changed in decades, and they're the real difference between someone who "knows Linux" and someone you'd trust with production.

#### Rule 1: Automate the Second Time
Do something by hand once to understand it. The second time, write it down. The third time, script it. Manual work is slow, but worse, it's *inconsistent*: you will skip a step at 11 PM. Automation is how one person safely runs fifty servers.

#### Rule 2: If It Isn't Written Down, It Doesn't Exist
Every server should have a short note answering: what is it for, who owns it, how do I restart it, where are its backups? Your future self, at 3 AM, is a stranger who has forgotten everything. Write for that stranger (Section 23).

#### Rule 3: Least Privilege
Give every person and every program the *minimum* access it needs, for the *minimum* time. The intern doesn't need `sudo` on the database server. The backup job doesn't need to delete old backups (and ideally can't, as Section 13 explains). Least privilege turns a mistake or a stolen password from a disaster into an inconvenience.

#### Rule 4: Change Control, Even If It's Just You
Before changing a production system, know three things: *what am I changing, how will I know it worked, and how do I undo it?* Write those in a ticket or a chat message, even if nobody reads it. This one habit prevents more outages than any tool (Section 24).

#### Rule 5: If It Isn't Monitored, It Isn't in Production
A service with no monitoring is a service you'll learn is down from an angry email. "Production" means *we would notice if it broke.* No alert, no production (Section 14).

#### Rule 6: A Backup You Haven't Restored Doesn't Exist
Backups fail silently: wrong folder, full disk, expired credentials, encryption key nobody saved. The only proof a backup works is a restore. Schedule restore drills like you schedule patches (Section 13).

#### Rule 7: Be Boring on Purpose
Choose the well-documented distro, the popular tool, the plain config. Exciting infrastructure pages you at night. Save your creativity for automation and for making things simpler.

> [!TIP]
> **The "undo" question is a superpower.** Before every command that changes something, ask *"how would I undo this?"* If the answer is "I can't," slow down: take a snapshot, copy the config file (`sudo cp file file.bak.$(date +%F)`), or schedule it for a quieter time.

There's also a people side to the mindset. You are a **service provider**. Users who report problems are giving you free monitoring. Say "thanks for flagging it," explain what happened in plain English, and never make someone feel stupid for asking. The BOFH is a cautionary tale, not a role model.


### 4. Your Lab, Your Distros and the Rules of the Road

You'll learn this job by doing it, and you need somewhere safe to break things. You also need to know the legal and ethical lines before you go poking at machines.

#### Build a Lab First
Every command in this guide is safe to practice on **virtual machines you own**. Three good options:

- **Your laptop:** UTM (Mac), Hyper-V or VirtualBox (Windows), or `virt-manager` with QEMU/KVM (Linux). The Linux guide's Section 10 shows how.
- **Multipass (Ubuntu VMs in one command):** `multipass launch 26.04 --name lab1` gives you a fresh Ubuntu server in about a minute; `multipass shell lab1` logs you in; `multipass delete --purge lab1` throws it away.
- **A cheap cloud VM:** a few dollars a month at any major provider. Great for practicing TLS and DNS, which need a public name. Set a billing alert first (Section 37).

For the scenario in Part 4 you'll want **three small VMs** (1–2 GB RAM each is plenty). Snapshot them before big experiments so a mistake costs you seconds, not an evening.

#### The Two Families You'll Meet

Almost every Linux server you'll administer belongs to one of two families. This guide shows both where they differ.

| | Debian family | Red Hat family |
| :--- | :--- | :--- |
| **Common server distros** | Ubuntu Server 26.04 LTS, Debian 13 | RHEL 10, Rocky Linux 10, AlmaLinux 10 |
| **Package tool** | `apt` (`.deb` packages) | `dnf` (`.rpm` packages) |
| **Network config** | netplan (Ubuntu), ifupdown (Debian) | NetworkManager (`nmcli`) |
| **Firewall front end** | `ufw` | `firewalld` (`firewall-cmd`) |
| **Mandatory access control** | AppArmor | SELinux |
| **Auto-updates** | `unattended-upgrades` | `dnf-automatic` |
| **Admin group** | `sudo` | `wheel` |

*(LTS means "Long-Term Support": Ubuntu's LTS releases get five years of standard security updates, more with Ubuntu Pro. Rocky and Alma are free rebuilds of Red Hat Enterprise Linux, which has a ten-year lifecycle. Long support windows are why servers run these instead of the newest desktop release.)*

> [!WARNING]
> **Only administer machines you're authorized to touch.** Logging into, scanning or "testing" a system without the owner's permission is illegal in most countries (in the US the Computer Fraud and Abuse Act, in the UK the Computer Misuse Act, and similar laws elsewhere), even if you mean well and even if the password was on a sticky note. At work, get access granted through the proper channel and in writing. If you stumble on a security hole in someone else's system, report it to the owner (many have a `security.txt` or disclosure page) rather than exploring it. Practice everything else in your own lab.

#### Licenses Matter Too
Linux distros are free, but not everything on a server is. RHEL needs a subscription (free for small personal use through Red Hat's developer program), Windows Server needs licenses and often per-user access licenses, and commercial software has EULAs that may restrict virtualization or count CPU cores. Part of the job is knowing what you're running and whether you're allowed to (Section 25).

> **Try It Yourself (15 mins):** Create two lab VMs, one Ubuntu Server 26.04 and one Rocky Linux 10 (or AlmaLinux 10). On each, run `cat /etc/os-release`, `hostnamectl`, and `systemctl --failed`. Note what's different. Take a snapshot of both and name it `clean`. You'll roll back to it more than once.

---

## Part 2: The Core Duties on Linux

Part 2 is the everyday toolbelt: one duty per section, each with the commands you'll actually type. Commands are shown for Ubuntu 26.04 LTS unless a note says otherwise; where the Red Hat family (RHEL, Rocky, Alma) differs, you'll see both.

### 5. Users, Groups and the Account Lifecycle

Accounts are where security starts and where it most often quietly rots. The classic small-company finding is a server with a dozen accounts, three belonging to people who left years ago, one of whom still has `sudo`. Managing the **lifecycle** of an account (create, change, remove) is one of your most important jobs.

#### The Moving Parts
Every Linux account is a line in `/etc/passwd` (name, numeric user ID or **UID**, home directory, shell). Password hashes live separately in `/etc/shadow`, readable only by root. **Groups** (`/etc/group`) bundle users so you grant access once to the group instead of to each person.

```bash
getent passwd alex          # Show alex's account line (works with LDAP/SSO users too)
id alex                     # UID, primary group, all groups
getent group sudo           # Who is in the sudo group? (wheel on Red Hat)
awk -F: '$3 >= 1000 && $3 < 65000 {print $1}' /etc/passwd   # Human accounts (UID 1000+)
```

#### Onboarding: Creating an Account
```bash
sudo useradd -m -s /bin/bash -c "Alex Rivera" alex   # -m makes a home dir, -c is a comment
sudo usermod -aG developers alex                     # -a APPENDS to groups; without it you REPLACE them
sudo install -d -m 700 -o alex -g alex /home/alex/.ssh
echo "ssh-ed25519 AAAAC3...FAKE-EXAMPLE-KEY alex@laptop" | sudo tee /home/alex/.ssh/authorized_keys
sudo chown alex:alex /home/alex/.ssh/authorized_keys && sudo chmod 600 /home/alex/.ssh/authorized_keys
```
*(Ubuntu also has the friendlier interactive `adduser alex`. On scripts and on the Red Hat family, stick with `useradd`. If you see `usermod -G` without `-a` in someone's notes, that's a classic way to accidentally remove a person from every other group.)*

No password needed: servers use **SSH keys** (Section 6). If they need one for `sudo`, set it with `sudo passwd alex` and force a change at first login with `sudo chage -d 0 alex`.

#### Offboarding: Removing Access the Same Day
When someone leaves, speed matters more than tidiness. **Lock first, delete later:**

```bash
sudo usermod -L -e 1 alex          # Lock the password AND expire the account (blocks key logins too)
sudo pkill -KILL -u alex           # End any running sessions and processes
sudo crontab -l -u alex            # Did they have scheduled jobs that something depends on?
sudo find / -xdev -user alex -not -path "/home/alex/*" 2>/dev/null | head   # Files they own elsewhere
```
`usermod -L` alone only locks the *password*; a user with an SSH key can still log in. Setting the expiry date to `1` (January 2, 1970) blocks every login method. Weeks later, once you're sure nothing depends on their files, archive the home directory and remove the account with `sudo userdel -r alex`.

```mermaid
stateDiagram-v2
    [*] --> Requested: Manager asks for access
    Requested --> Active: Account created, keys added, groups set
    Active --> Changed: Role change (groups adjusted)
    Changed --> Active
    Active --> Locked: Person leaves (same day)
    Locked --> Archived: Files reviewed and archived
    Archived --> [*]: Account deleted
```

**Offboarding is more than the Linux account.** Also remove their key from every `authorized_keys` file, rotate any shared passwords or API keys they knew, remove them from the cloud console, the password manager, the VPN, the monitoring system and the on-call rotation. A checklist (Section 23) is the only way this happens reliably.

#### Service Accounts
Programs should run as their own unprivileged users, not as root and not as a human. Create them as **system accounts** with no login shell:
```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin myapp
```

> **Try It Yourself (5 mins):** In your lab VM, create a user `testuser`, add them to a new group `testers` (`sudo groupadd testers`), check with `id testuser`, then lock and expire the account and confirm with `sudo chage -l testuser`. Finally remove it with `sudo userdel -r testuser`.

### 6. `sudo` and SSH Key Management

Two files decide who really controls a Linux server: the **sudoers** configuration (who can act as root) and the **`authorized_keys`** files (who can log in at all). Treat both as security-critical.

#### `sudo` the Right Way
The Linux guide's Section 4 explains what `sudo` is. As an admin, you also decide *who* gets it. The simplest policy: members of one admin group get full `sudo`, everyone else gets none.

```bash
sudo usermod -aG sudo alex      # Ubuntu/Debian admin group
sudo usermod -aG wheel alex     # RHEL/Rocky/Alma admin group
```

For anything more specific, **never edit `/etc/sudoers` directly**. Put a small file in `/etc/sudoers.d/` and always edit with `visudo`, which checks syntax before saving. A typo in sudoers can lock *everyone* out of root.

```bash
sudo visudo -f /etc/sudoers.d/deploy
```
```text
# Let the deploy group restart the app and nothing else, without a password
%deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart myapp, /usr/bin/systemctl status myapp
```
```bash
sudo visudo -c                  # Check every sudoers file for errors
sudo -l -U alex                 # What exactly can alex run?
```

*(Ubuntu 26.04 ships `sudo-rs`, a memory-safe rewrite of `sudo` in Rust, as its default. Everyday usage and the sudoers format are the same for the cases in this guide; a few rarely used options differ, so check `man sudoers` on your system if something exotic doesn't work.)*

> [!CAUTION]
> **`NOPASSWD: ALL` is root without a password.** So is letting someone run an editor, a shell, `find`, `tar`, `less` or most interpreters with `sudo`, because those programs can launch a root shell. Grant specific commands with full paths, and keep the list short.

#### SSH Keys at Scale
The Linux guide's Section 17 covers making a key pair. On the server side, the admin's jobs are:

1. **One key per person per device**, with a comment that says whose it is: `ssh-keygen -t ed25519 -C "alex@work-laptop"`. Shared keys ("the team key") make offboarding impossible.
2. **Know what's authorized.** Keys pile up in `~/.ssh/authorized_keys` files all over the fleet. Audit them:
   ```bash
   sudo find /home /root -name authorized_keys -exec sh -c 'echo "== $1"; cut -d" " -f3- "$1"' _ {} \;
   ```
   That prints each file and the comments of the keys in it. A key with no comment, or a name you don't recognize, deserves a question.
3. **Fingerprint, don't eyeball.** `ssh-keygen -lf ~/.ssh/authorized_keys` prints a short fingerprint per key so you can compare keys without reading 80 characters of base64.
4. **Manage keys centrally once you have more than a few servers.** Ansible's `ansible.posix.authorized_key` module (Section 22) can add and *remove* keys across every server from one list, which turns offboarding from an afternoon into one command.

Bigger shops avoid `authorized_keys` sprawl with **SSH certificates**: an internal CA signs each user's key for a few hours, and servers trust the CA instead of individual keys (Smallstep, Teleport and HashiCorp Vault automate this).

> **Try It Yourself (5 mins):** In your lab, create `/etc/sudoers.d/testers` with `visudo -f` granting the `testers` group only `/usr/bin/systemctl status ssh`. Add a test user to the group, `su - testuser`, and confirm `sudo systemctl status ssh` works but `sudo whoami` is refused. Then delete the file.

### 7. Centralized Identity: LDAP, FreeIPA and SSO (in Brief)

With three servers, local accounts are fine. With thirty servers and forty employees, creating every user on every machine (and remembering to remove them everywhere) breaks down. **Centralized identity** means accounts live in one directory, and every server asks that directory who you are.

#### The Analogy
Local accounts are like every office in a building keeping its own guest list. A directory is the front desk: one list, one badge, and when someone leaves, you deactivate the badge once and every door stops opening.

#### The Pieces You'll Hear About
- **LDAP (Lightweight Directory Access Protocol):** the standard protocol for querying a directory of users, groups and machines. OpenLDAP is the classic open-source server; Microsoft's Active Directory speaks LDAP too (Section 36).
- **Kerberos:** a ticket-based authentication protocol. You prove your identity once and get a time-limited ticket that other services accept. Active Directory and FreeIPA both use it.
- **FreeIPA / Red Hat Identity Management:** an all-in-one Linux identity server (LDAP + Kerberos + DNS + a certificate authority + central sudo rules and host-based access control). It's the "Active Directory for Linux shops."
- **SSSD (System Security Services Daemon):** the client piece on each Linux server. It talks to LDAP, FreeIPA or Active Directory, caches identities so logins still work if the directory is briefly unreachable, and makes directory users appear in `getent passwd`.
- **SSO (Single Sign-On) and identity providers:** for web apps and cloud consoles, companies use an **IdP** such as Microsoft Entra ID, Okta, Google Workspace, Keycloak or Authentik. Apps trust the IdP using **SAML** or **OpenID Connect (OIDC)**. You log in once, with **MFA**, and get into everything you're allowed to.

```mermaid
flowchart TD
    U["Employee"] --> IdP["Identity provider (Entra ID, Okta, Keycloak)"]
    IdP -->|"SAML / OIDC"| Apps["Web apps and cloud consoles"]
    U -->|"SSH"| S1["Linux server (SSSD)"]
    S1 -->|"LDAP + Kerberos"| Dir["Directory (FreeIPA or Active Directory)"]
    Dir -.->|"sync"| IdP
```

#### What Joining Looks Like
On a Red Hat family server joining a FreeIPA domain, the whole client setup is one command:
```bash
sudo dnf install ipa-client
sudo ipa-client-install --domain=corp.example.com --mkhomedir
```
Joining Active Directory is similar with `realmd` (`sudo realm join corp.example.com`). Afterward, `id alex` shows the directory user and access is controlled centrally.

**Don't build this in your first month.** For a small shop, a well-maintained Ansible list of users and keys (Section 33) is simpler and safer than running your own directory. Put SSO on the *cloud consoles and SaaS apps* first, because that's where stolen passwords hurt most. Revisit FreeIPA or AD once you have more servers than you can count on two hands.

Keep one or two **break-glass** local admin accounts (with long random passwords stored in a sealed place, like a password manager vault with restricted access) so you can still log in when the directory is down.

> **Try It Yourself (3 mins):** On any Linux machine, run `getent passwd | wc -l` and `cat /etc/nsswitch.conf | grep -E 'passwd|group'`. The `nsswitch.conf` lines show where the system looks up users: `files` means local files, and `sss` means SSSD (a directory). That one file is how a server "knows" to ask the front desk.

### 8. Package Management and Patching Strategy

Most breaches don't involve genius hackers. They involve software with a vulnerability that was fixed months ago and never patched. Keeping servers patched is the single highest-value routine job you have, and doing it *safely* is a skill.

The Linux guide's Section 12 covers `apt` and `dnf` basics. Here we're interested in strategy: what to patch, when, how automatically, and how to handle reboots.

#### See What's Pending
```bash
# Ubuntu / Debian
sudo apt update
apt list --upgradable
# RHEL / Rocky / Alma
sudo dnf check-update
sudo dnf updateinfo list --security     # Just the security advisories
```

#### Patch Tiers: A Simple Policy
| Kind of update | How | When |
| :--- | :--- | :--- |
| **Security updates** | Automatic, every day | As soon as they're released |
| **Regular bug-fix updates** | Batched, by you or Ansible | Weekly or monthly maintenance window |
| **Kernel updates** | Installed automatically, applied by reboot | Next maintenance window (or live-patched) |
| **Major release upgrades** (24.04 → 26.04) | A planned project with a test server first | When the old release nears end of support |

#### Automatic Security Updates
**Ubuntu/Debian: `unattended-upgrades`.** It's installed on Ubuntu Server by default and applies security updates daily. Check and tune it:
```bash
sudo dpkg-reconfigure -plow unattended-upgrades   # Turn it on if it isn't
cat /etc/apt/apt.conf.d/20auto-upgrades           # Should show both lines set to "1"
sudo unattended-upgrade --dry-run --debug | tail  # What would it do right now?
```
Tune it in `/etc/apt/apt.conf.d/50unattended-upgrades` (for example `Unattended-Upgrade::Automatic-Reboot "false";` so reboots wait for your window). Its log lives in `/var/log/unattended-upgrades/`.

**RHEL family: `dnf-automatic`.**
```bash
sudo dnf install dnf-automatic
sudo sed -i 's/^upgrade_type = .*/upgrade_type = security/; s/^apply_updates = .*/apply_updates = yes/' /etc/dnf/automatic.conf
sudo systemctl enable --now dnf-automatic.timer
systemctl list-timers dnf-automatic.timer
```
*(Fedora's newer DNF5 moved this to the `dnf5-plugin-automatic` package with config in `/etc/dnf/dnf5-plugins/automatic.conf`. Check which `dnf` your distro ships with `dnf --version`.)*

#### Reboots: The Part People Skip
Updating a library or kernel on disk doesn't help programs that already loaded the old version. Until they restart (or the machine reboots), you're still running the vulnerable code.
```bash
cat /var/run/reboot-required 2>/dev/null       # Ubuntu: exists if a reboot is needed
cat /var/run/reboot-required.pkgs 2>/dev/null  # ...and which packages asked for it
sudo dnf needs-restarting -r                   # RHEL family: exits 1 if a reboot is needed
sudo needrestart -r l                          # Ubuntu: list services still running old libraries
```

#### Maintenance Windows
A **maintenance window** is an agreed, announced time when you're allowed to disrupt things, such as *"Tuesdays 06:00–07:00, monthly."* Within it: snapshot or back up, update, reboot, verify services, and post an "all clear" (Section 24 has templates). Patch the least important server first, wait a day, then the rest. That's a poor man's **canary**, and it catches most bad updates.

#### Kernel Live Patching
Some fixes can be applied to the *running* kernel without a reboot. Canonical's **Livepatch** (part of Ubuntu Pro, free for a small number of personal machines) and Red Hat's **kpatch** do this for critical kernel vulnerabilities. Live patching buys you time; it doesn't replace reboots forever, because not every fix can be live-patched and userspace still needs restarting.

> **Try It Yourself (10 mins):** On your Ubuntu VM, run `sudo unattended-upgrade --dry-run --debug` and read what it considers. On your Rocky VM, run `sudo dnf updateinfo list --security`. Then patch both fully, check whether a reboot is required with the commands above, and reboot if so.

### 9. Services with systemd: Units, Overrides and Timers

The Linux guide (Section 19) introduced `systemctl` and `journalctl`. As the admin, you'll also *write* and *modify* services, and you need to do it in a way that survives package updates.

#### What a Unit Is
**systemd** manages everything as **units**: services (`.service`), timers (`.timer`), mounts (`.mount`), sockets (`.socket`) and more. A unit file is a short INI-style text file. Packages install theirs in `/usr/lib/systemd/system/`; **yours** go in `/etc/systemd/system/`, which always wins.

A complete service for a small app:
```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My small web app
After=network-online.target
Wants=network-online.target

[Service]
User=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/server --port 8080
Restart=on-failure
RestartSec=5
EnvironmentFile=-/etc/myapp/env

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload            # Re-read unit files after any change
sudo systemctl enable --now myapp       # Start now and at boot
systemctl status myapp
```
`Restart=on-failure` gives you automatic recovery from crashes. The `-` before the `EnvironmentFile` path means "fine if it doesn't exist."

#### Overrides: Change a Package's Service Without Editing It
Never edit files under `/usr/lib/systemd/system/`: the next package update will overwrite your change. Use a **drop-in override** instead:
```bash
sudo systemctl edit nginx
```
This opens an editor for `/etc/systemd/system/nginx.service.d/override.conf`. Add only what you're changing:
```ini
[Service]
Restart=on-failure
RestartSec=3
LimitNOFILE=65536
```
Save, and `systemctl edit` reloads systemd for you. To see the final merged result: `systemctl cat nginx`. To undo: `sudo systemctl revert nginx`.

#### Hardening a Service in Five Lines
systemd can sandbox a service with a few directives. These are safe for most simple apps that only write to their own data directory:
```ini
[Service]
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
ReadWritePaths=/var/lib/myapp
```
`systemd-analyze security myapp` scores how exposed a service is and lists the options you could add.

#### Timers: Cron's Modern Replacement
A **timer** is a unit that starts another unit on a schedule. Compared with cron, timers log to the journal, can catch up on runs missed while the machine was off (`Persistent=true`), and can add random delays so fifty servers don't hit the backup target at the same second.

```ini
# /etc/systemd/system/cleanup.service
[Unit]
Description=Delete temp uploads older than 7 days

[Service]
Type=oneshot
ExecStart=/usr/bin/find /var/lib/myapp/tmp -type f -mtime +7 -delete
```
```ini
# /etc/systemd/system/cleanup.timer
[Unit]
Description=Run cleanup daily

[Timer]
OnCalendar=daily
RandomizedDelaySec=30min
Persistent=true

[Install]
WantedBy=timers.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cleanup.timer
systemctl list-timers                     # Every timer, when it last ran, when it runs next
sudo systemctl start cleanup.service      # Run the job right now to test it
systemd-analyze calendar "Mon *-*-* 03:00"   # Check what a calendar expression means
```

> **Try It Yourself (10 mins):** Create a timer that writes the date to `/tmp/heartbeat.log` every minute (`OnCalendar=minutely`, with `ExecStart=/bin/sh -c 'date >> /tmp/heartbeat.log'`). Enable it, watch the file grow with `tail -f`, check `systemctl list-timers`, then disable and delete both units and run `daemon-reload`.

### 10. Logs: journald, rsyslog, Rotation and Central Logging

Logs are the server's diary. When something breaks, the explanation is almost always already written down somewhere; your job is to know where, keep the diary from filling the disk, and keep a copy somewhere an attacker or a dead disk can't erase.

#### Two Logging Systems, Side by Side
Modern Linux usually runs both:
- **journald** (part of systemd) collects logs from every service, the kernel and boot, and stores them in a structured binary journal you read with `journalctl`.
- **rsyslog** is the classic text-file logger. On Ubuntu and Debian it writes `/var/log/syslog` and `/var/log/auth.log`; on the Red Hat family it writes `/var/log/messages` and `/var/log/secure` (and on some minimal installs it isn't installed at all, leaving only the journal).

#### `journalctl` Beyond the Basics
```bash
journalctl -b -p err                 # Errors and worse since this boot
journalctl -b -1 -e                  # The previous boot, jumped to the end (why did it crash?)
journalctl -u ssh --since today      # One service, today ("sshd" on Red Hat)
journalctl -k --since "1 hour ago"   # Kernel messages only (disk errors, OOM kills)
journalctl _UID=1001 --since -2h     # Everything logged by one user's processes
journalctl --disk-usage              # How big is the journal?
```
By default some distros keep the journal only in memory, so it vanishes on reboot. Make it persistent, and cap its size, with a drop-in:
```bash
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nStorage=persistent\nSystemMaxUse=1G\n' | sudo tee /etc/systemd/journald.conf.d/50-local.conf
sudo systemctl restart systemd-journald
```

#### Log Rotation
Text logs grow forever unless something trims them. **logrotate** runs daily (from a systemd timer) and renames, compresses and eventually deletes old log files according to rules in `/etc/logrotate.d/`. Your app's logs need a rule too:
```text
# /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```
That keeps two weeks of compressed logs. `copytruncate` is for apps that don't know how to reopen their log file; better-behaved apps use a `postrotate` script that sends a reload signal instead. Test a rule without waiting a day:
```bash
sudo logrotate --debug /etc/logrotate.d/myapp     # Dry run: what would happen?
sudo logrotate --force /etc/logrotate.d/myapp     # Do it now
```

#### Central Logging
Once you have more than a couple of servers, logging into each to read logs gets old fast, and logs that live only on the server can be deleted by whoever breaks into it. Ship a copy somewhere central.

The simplest version is rsyslog forwarding to another rsyslog server:
```text
# On each client: /etc/rsyslog.d/90-forward.conf
*.* @@logs.example.com:514
```
(`@@` means TCP, `@` UDP. The log server loads rsyslog's `imtcp` input module to listen on port 514; allow that port only from your own servers, and use TLS or a VPN across the internet.)

When you want search and dashboards, the popular stacks are **Grafana Loki** (with the Grafana Alloy agent), the **Elastic stack** (Elasticsearch/OpenSearch plus a shipper), or a hosted service. Loki pairs naturally with the Prometheus and Grafana setup in Section 14.

> **Try It Yourself (5 mins):** Run `logger -p user.warning "hello from the log test"` and then find your message with `journalctl -p warning --since -5min` and `sudo grep "log test" /var/log/syslog` (or `/var/log/messages` on Rocky). You just watched one message travel through both logging systems.

### 11. Storage I: Disks, Partitions, Filesystems and `fstab`

"No space left on device" is the most common avoidable outage in system administration, and storage mistakes are the ones that lose data. Storage is a stack of layers; once you can see the layers, it stops being scary.

```mermaid
flowchart TD
    D["Physical or virtual disk (/dev/sda, /dev/nvme0n1, /dev/vdb)"] --> P["Partition (/dev/sdb1)"]
    P --> PV["LVM physical volume (optional)"]
    PV --> VG["LVM volume group"]
    VG --> LV["LVM logical volume (/dev/vg_data/lv_app)"]
    LV --> FS["Filesystem (ext4, XFS, Btrfs)"]
    P -.->|"without LVM"| FS
    FS --> M["Mount point (/srv/data)"]
```

#### See What You Have
```bash
lsblk -f                     # Every disk, partition, filesystem type, UUID and mount point
df -hT                       # Mounted filesystems with type and free space
sudo blkid                   # UUIDs and types
sudo fdisk -l /dev/vdb       # Partition table of one disk
```
Disk names depend on hardware: `sda` for SATA/SCSI (and many cloud disks), `nvme0n1` for NVMe, `vda` for many virtual disks. **Names can change between boots** when disks are added or reordered, which is why you'll refer to filesystems by UUID.

#### Choosing a Filesystem
| Filesystem | Use it when | Notes |
| :--- | :--- | :--- |
| **ext4** | You want the safe default | Mature, fast, can grow and shrink (shrink only while unmounted). Ubuntu's default. |
| **XFS** | Large files, big volumes, RHEL family | RHEL's default. Grows online but **cannot shrink**. |
| **Btrfs** | You want snapshots and checksums built in | Copy-on-write; great for snapshots. Avoid its RAID5/6 modes. Fedora desktop default. |
| **ZFS** | Storage servers, NAS, data you really care about | Pools, checksums, snapshots, send/receive replication. Not in the mainline kernel for licensing reasons, but packaged on Ubuntu (`zfsutils-linux`). |

#### Add a New Disk, Start to Finish
Say you attach a new 50 GB disk that appears as `/dev/vdb`:
```bash
sudo parted /dev/vdb --script mklabel gpt mkpart data ext4 0% 100%   # GPT label, one partition
sudo mkfs.ext4 -L data /dev/vdb1          # Make the filesystem (this ERASES the partition)
sudo mkdir -p /srv/data
sudo blkid /dev/vdb1                      # Copy the UUID it prints
```

#### Mounting Permanently with `fstab`
`/etc/fstab` lists what to mount at boot. Always use the **UUID**, never `/dev/vdb1`:
```text
# <device>                                  <mount>    <type> <options>          <dump> <pass>
UUID=3f2a9c1e-0000-4000-8000-123456789abc   /srv/data  ext4   defaults,nofail    0      2
```
`nofail` lets the server finish booting even if this disk is missing (critical for non-system disks on cloud VMs). The last number is the boot-time check order: `1` for the root filesystem, `2` for others, `0` for none.

```bash
sudo findmnt --verify            # Check fstab syntax and devices before you reboot
sudo systemctl daemon-reload     # systemd generates mount units from fstab
sudo mount -a                    # Mount everything in fstab that isn't mounted yet
df -h /srv/data
```

> [!WARNING]
> **A broken `fstab` can leave a server unbootable.** On a cloud VM with no console access, that can mean a very long night. Always run `findmnt --verify` and `mount -a` after editing, and only reboot once both are clean. Keep a backup: `sudo cp /etc/fstab /etc/fstab.bak.$(date +%F)`.

> **Try It Yourself (10 mins):** Add a small second virtual disk to your Ubuntu VM in your hypervisor's settings. Find it with `lsblk`, partition it, format it ext4, mount it at `/srv/data` via UUID in `fstab`, run `findmnt --verify`, reboot, and confirm it came back with `df -h`.

### 12. Storage II: LVM, RAID, Growing Disks, SMART and Quotas

Section 11 got a disk mounted. This section is about the problems that come later: running out of space, disks that die, and users who fill everything up.

#### LVM: Flexible Volumes
**LVM (Logical Volume Manager)** adds a layer between partitions and filesystems. Think of physical disks as bank deposits, the **volume group** as the account balance, and **logical volumes** as spending money you can move around. You can add a disk to the group and grow a volume onto it while the server keeps running.
```bash
sudo pvcreate /dev/vdc                         # Mark a disk as an LVM physical volume
sudo vgcreate vg_data /dev/vdc                 # Create a volume group from it
sudo lvcreate -n lv_app -L 20G vg_data         # Carve out a 20 GB logical volume
sudo mkfs.xfs /dev/vg_data/lv_app
sudo pvs; sudo vgs; sudo lvs                   # Summaries of each layer
```
Both Ubuntu Server's installer (by default) and the RHEL family's put the root filesystem on LVM, so you'll meet it on day one.

#### Growing a Disk (the Most Common Storage Task)
Cloud providers let you enlarge a virtual disk in the console. The OS doesn't use the new space until you grow each layer, from the bottom up:
```bash
lsblk                                          # Confirm the disk is now bigger
sudo growpart /dev/vda 3                       # Grow partition 3 to fill the disk (cloud-guest-utils package)
sudo pvresize /dev/vda3                        # If LVM: tell LVM the partition grew
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv   # Grow the LV AND its filesystem (-r)
df -h /
```
Without LVM, after `growpart` run `sudo resize2fs /dev/vda1` for ext4 or `sudo xfs_growfs /` for XFS (XFS takes the mount point). All of these work online.

#### RAID: Surviving a Dead Disk
**RAID** combines disks so the failure of one doesn't take your data down. It protects against *hardware failure*, not against deletion, ransomware or a bad command. **RAID is not a backup.**

| Level | Minimum disks | Survives | Usable space | Typical use |
| :--- | :--- | :--- | :--- | :--- |
| **RAID 0** (striping) | 2 | Nothing: any failure loses everything | 100% | Scratch space only |
| **RAID 1** (mirror) | 2 | 1 disk failure | 50% | Boot disks, small servers |
| **RAID 5** (parity) | 3 | 1 disk failure | (n−1)/n | Older file servers; risky with large disks |
| **RAID 6** (double parity) | 4 | 2 disk failures | (n−2)/n | Large-disk file servers |
| **RAID 10** (mirrored stripes) | 4 | 1 per mirror pair | 50% | Databases, anything needing speed and safety |

On Linux, software RAID is managed by `mdadm`:
```bash
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/vdb /dev/vdc
cat /proc/mdstat                     # Health and rebuild progress
sudo mdadm --detail /dev/md0
```
(ZFS mirrors and RAID-Z are the other common choice on storage servers. In the cloud, the provider handles disk redundancy for you, so you usually don't run RAID on cloud VMs.)

#### SMART: Hear Disks Complain Before They Die
Physical disks track their own health with **SMART** (Self-Monitoring, Analysis and Reporting Technology). The `smartmontools` package reads it:
```bash
sudo apt install smartmontools         # or: sudo dnf install smartmontools
sudo smartctl -H /dev/sda              # Overall health: PASSED or FAILED
sudo smartctl -a /dev/nvme0            # Full report (watch reallocated sectors, media errors, wear)
sudo systemctl enable --now smartmontools   # Background monitoring ("smartd" on Red Hat)
```
Rising reallocated or pending sector counts mean *order a replacement now*. (Virtual disks don't expose SMART.)

#### Quotas: Stop One User Filling the Disk
On shared servers, **quotas** cap how much space each user or group can use. On XFS, add the `uquota` mount option in `fstab`, run `sudo systemctl daemon-reload`, then **unmount and mount it fresh** (`sudo umount /srv/data && sudo mount /srv/data` — XFS cannot turn quotas on with a live `mount -o remount`; for `/`, pass `rootflags=uquota` at boot and reboot), and set limits:
```bash
sudo xfs_quota -x -c 'limit bsoft=9g bhard=10g alex' /srv/data
sudo xfs_quota -x -c 'report -h' /srv/data
```
ext4 uses the `usrquota` option and the `quota` tools. For a single app, a dedicated logical volume is often simpler: it can only fill itself.

> **Try It Yourself (10 mins):** Add two small virtual disks to a lab VM. Create an LVM volume group on the first, a 1 GB logical volume, and an ext4 filesystem on it. Then add the second disk to the group with `vgextend` and grow the volume with `lvextend -r -L +1G`. Watch `df -h` change without unmounting anything.

### 13. Backups: 3-2-1, restic, Snapshots and Restore Drills

Everything else in this guide is about keeping things running. Backups are about getting them back when they stop. Disks die, people run the wrong `rm`, ransomware encrypts shares, cloud accounts get closed by mistake. Only backups fix those.

#### The 3-2-1 Rule
Keep **3** copies of your data, on **2** different kinds of storage, with **1** copy off-site. A popular modern extension is **3-2-1-1-0**: one copy also **immutable or offline** (can't be changed or deleted, even by an admin, for a set period), and **0** errors when you test restores.

```mermaid
flowchart LR
    Prod["Production data on the server"] --> Local["Copy 2: local backup repo (another disk or NAS)"]
    Prod --> Off["Copy 3: off-site repo (object storage, other region)"]
    Off --> Imm["Immutable: object lock or append-only"]
    Local --> Test["Monthly restore drill"]
    Off --> Test
```

#### Snapshots vs. Backups
A **snapshot** (LVM, Btrfs, ZFS, or a cloud disk snapshot) is a frozen view of a volume at a moment in time. It's fast and great before risky changes. But many snapshots live on the same system or account as the original, so they die with it. A **backup** is an independent copy somewhere else, restorable even if the original machine and its disks are gone. Use snapshots for *"undo the last hour"* and backups for *"the server is gone."*

#### What to Back Up
Not the whole operating system. A server you can rebuild with Ansible (Part 3) needs only its **data** and the few things automation doesn't recreate: application data, database **dumps**, uploaded files, `/etc` (handy as a reference), and secrets stored safely elsewhere. Don't copy a running database's raw files; dump it first:
```bash
sudo install -d -m 700 -o postgres -g postgres /var/backups/postgres
sudo -u postgres sh -c 'umask 077 && pg_dump -Fc -f "/var/backups/postgres/shop-$(date +%F).dump" shop'   # PostgreSQL
sudo sh -c 'umask 077 && mysqldump --single-transaction --all-databases > /var/backups/mysql.sql'          # MySQL/MariaDB
```

#### restic: The Friendly Modern Backup Tool
**restic** (and its cousin **BorgBackup**) does **encrypted, deduplicated, incremental** backups: after the first run, each backup only stores what changed, and every backup still looks like a full snapshot when you restore. restic can write to a local disk, an SFTP server or S3-compatible object storage.
```bash
sudo apt install restic                         # dnf install restic (EPEL) on Rocky/Alma
export RESTIC_REPOSITORY=sftp:backup@backup1.example.com:/srv/restic/web1
export RESTIC_PASSWORD_FILE=/root/.restic-pass  # chmod 600; ALSO store this password off the server
restic init                                     # Create the repository (once)
restic backup /etc /var/www /var/backups        # Run a backup
restic snapshots                                # List backups
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 12 --prune   # Retention policy
restic check                                    # Verify repository integrity
```

> [!CAUTION]
> **Lose the repository password, lose every backup.** restic encrypts everything, and there is no recovery without the key. Store it in your password manager *and* in a sealed break-glass location, never only on the server being backed up.

#### Protect Backups from the Server Itself
If an attacker (or ransomware) gets root on `web1` and `web1` can delete its own backups, you have no backups. Options: give the server **append-only** access (restic's `rest-server --append-only`, Borg's `--append-only` mode), use object storage with **object lock** (immutability), or have the backup server *pull* from production instead of production pushing.

#### Restore Drills
Once a month, pick a random file and once a quarter, a whole service, and restore it somewhere harmless:
```bash
restic restore latest --target /tmp/restore-test --include /var/www/html/index.html
diff /tmp/restore-test/var/www/html/index.html /var/www/html/index.html && echo "Restore OK"
```
Time a full restore: that's your real **RTO** (Recovery Time Objective, how long you'll be down). The age of your newest backup is your **RPO** (Recovery Point Objective, how much work you'll lose). Section 31 does a full drill.

> **Try It Yourself (10 mins):** Install restic on a lab VM, create a local repository with `restic init --repo /srv/restic-test`, back up `/etc`, delete a copy of a file you made in `/etc`, and restore it from the snapshot. Then run `restic check`. You now know more about your backups than most small companies do.

### 14. Monitoring and Alerting: Prometheus, Grafana and Uptime Kuma

Remember Rule 5: *if it isn't monitored, it isn't in production.* Monitoring answers two questions: **"Is it working right now?"** (alerts) and **"What's normal, and how is it changing?"** (dashboards and history). You need both.

#### Two Kinds of Checks
- **Black-box (outside-in) checks** test what users experience: *does `https://shop.example.com` return 200 within two seconds? Does the certificate expire soon?* If these fail, users are hurting.
- **White-box (inside-out) metrics** measure the machine's internals: CPU, memory, disk, network, service-specific numbers. They explain *why* the black-box check failed, and they warn you before it does (a disk at 85% and climbing).

#### Uptime Kuma: Black-Box Monitoring in Five Minutes
**Uptime Kuma** is a self-hosted status checker with a friendly web UI. It pings websites, TCP ports, DNS records and more, tracks certificate expiry, and notifies you through email, Slack, Discord, Telegram, ntfy and dozens of other channels. Run it on a machine *outside* the servers it watches (if it lives on `web1` and `web1` dies, nobody tells you):
```bash
docker run -d --restart=unless-stopped --name uptime-kuma \
  -p 127.0.0.1:3001:3001 -v uptime-kuma:/app/data louislam/uptime-kuma:2
```
Put it behind a reverse proxy with TLS, or reach it over SSH/VPN. *(Containers are covered in the Pro Enough Guide to VMs, Docker & Kubernetes. Note the `127.0.0.1:` prefix, which keeps the port off the public internet.)*

#### Prometheus + node_exporter + Grafana: The Standard Metrics Stack
- **node_exporter** runs on each server and exposes hundreds of system metrics as plain text on port 9100.
- **Prometheus** *scrapes* (pulls) those metrics every 15 seconds or so, stores them as time series, and evaluates **alert rules**.
- **Alertmanager** receives firing alerts, groups and deduplicates them, and routes them to email, chat or a paging service.
- **Grafana** draws dashboards from Prometheus (and Loki, and many other sources).

```mermaid
flowchart LR
    N1["web1: node_exporter :9100"] --> P["Prometheus (scrapes, stores, evaluates rules)"]
    N2["db1: node_exporter :9100"] --> P
    N3["files1: node_exporter :9100"] --> P
    P --> AM["Alertmanager (group, route, silence)"]
    AM --> Chat["Email / chat / pager"]
    P --> G["Grafana dashboards"]
    K["Uptime Kuma (outside checks)"] --> Chat
```

On Ubuntu, all of it except Grafana is in the standard repositories:
```bash
sudo apt install prometheus-node-exporter          # On every server
sudo apt install prometheus prometheus-alertmanager # On the monitoring server
curl -s localhost:9100/metrics | grep ^node_load1  # A metric, straight from the exporter
```
Tell Prometheus what to scrape in `/etc/prometheus/prometheus.yml`:
```yaml
scrape_configs:
  - job_name: node
    static_configs:
      - targets: ["web1.example.com:9100", "db1.example.com:9100", "files1.example.com:9100"]
```
Then add a rule file (listed under `rule_files:` in the same config) with a few alerts that matter:
```yaml
groups:
  - name: basics
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 5m
        labels: { severity: page }
        annotations: { summary: "{{ $labels.instance }} has been unreachable for 5 minutes" }
      - alert: DiskFillingUp
        expr: (node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"} / node_filesystem_size_bytes) < 0.10 and node_filesystem_readonly == 0
        for: 15m
        labels: { severity: ticket }
        annotations: { summary: "{{ $labels.instance }} {{ $labels.mountpoint }} is over 90% full" }
```
`promtool check config /etc/prometheus/prometheus.yml` validates everything before you restart. Install Grafana from Grafana Labs' own package repository, add Prometheus as a data source, and import a community "Node Exporter Full" dashboard.

**Don't expose port 9100 to the internet.** node_exporter has no authentication by default and reveals a lot about your machine. Allow it only from the Prometheus server's IP in the firewall (Section 17).

#### Alert Fatigue: The Silent Killer
An alert that fires often and means nothing teaches people to ignore *all* alerts. Rules for sane alerting:
- **Page only for things a human must fix now, and that users feel.** "Site down" pages. "CPU at 80% for a minute" doesn't.
- **Everything else becomes a ticket or a daily summary.** A disk at 90% is a tomorrow problem.
- **Every alert needs a runbook link** saying what to check first (Section 23).
- **Use `for:` durations** so brief blips don't fire.
- **Review alerts monthly.** Delete or fix any alert that fired without anyone needing to act.

> **Try It Yourself (15 mins):** On a lab VM, install `prometheus` and `prometheus-node-exporter`, add the node job above (targeting `localhost:9100`), restart Prometheus, then open `http://<vm-ip>:9090` (or tunnel with `ssh -L 9090:localhost:9090 lab1`) and query `node_memory_MemAvailable_bytes` and `rate(node_cpu_seconds_total{mode="idle"}[5m])`. Then stop node_exporter and watch `up` go to 0.

### 15. Performance Triage and the USE Method

"The server is slow" is the vaguest bug report in computing. Without a method, people guess, reboot, and learn nothing. With a method, you can find the bottleneck in about five minutes.

#### The USE Method
Brendan Gregg's **USE method** says: for every **resource** (CPU, memory, disk, network), check three things:
- **Utilization:** how busy is it? (percentage of time or capacity used)
- **Saturation:** is work queuing up waiting for it?
- **Errors:** is it failing?

It's like a supermarket checkout: utilization is how many cashiers are busy, saturation is how long the lines are, errors are the broken card readers. A store can be 100% utilized and fine; it's the long lines that make customers angry.

| Resource | Utilization | Saturation | Errors |
| :--- | :--- | :--- | :--- |
| **CPU** | `mpstat -P ALL 1` (%usr+%sys) | `vmstat 1` column `r` > CPU count; load average | `dmesg` for machine-check errors |
| **Memory** | `free -h` (look at `available`) | `vmstat 1` columns `si`/`so` (swapping); OOM kills in `journalctl -k` | `dmesg` for ECC/memory errors |
| **Disk** | `iostat -xz 1` column `%util` | `iostat` `aqu-sz`, high `r_await`/`w_await` | `dmesg`, `smartctl` |
| **Network** | `sar -n DEV 1` vs. link speed | `ss -s`, dropped packets in `ip -s link` | `ip -s link` errors, `ethtool -S` |

(`mpstat`, `iostat` and `sar` come in the `sysstat` package.)

#### The 60-Second Checklist
Log in and run these, in order:
```bash
uptime                 # Load averages: 1, 5, 15 minutes. Rising or falling?
dmesg -T | tail        # Kernel complaints: OOM killer, disk errors, network resets
vmstat 1 5             # r (run queue), si/so (swap), wa (waiting on I/O), us/sy/id CPU split
mpstat -P ALL 1 3      # Is one CPU pegged while others idle? (single-threaded bottleneck)
pidstat 1 3            # Which processes are using CPU right now?
iostat -xz 1 3         # Per-disk utilization and latency
free -h                # Memory and swap
sar -n DEV 1 3         # Network throughput per interface
top                    # Or htop: the overview, sorted by CPU (press M for memory)
```

#### Reading Load Average Correctly
**Load average** is the average number of processes that are running *or waiting* (on Linux, including waiting for disk). Compare it to the CPU count (`nproc`): a load of 4 on a 4-core machine is full; on a 32-core machine it's barely awake. High load with low CPU usage and high `wa` usually means **disk** is the bottleneck, not CPU.

#### Pressure Stall Information
Modern kernels report how much time tasks spend stalled waiting for CPU, memory or I/O, which is saturation measured directly:
```bash
cat /proc/pressure/cpu /proc/pressure/memory /proc/pressure/io
```
`some avg10=25.00` means that, over the last 10 seconds, at least one task was stalled 25% of the time. Climbing memory pressure is an early warning before the OOM killer shows up.

> **Try It Yourself (10 mins):** In one SSH session run `vmstat 1`. In another, create CPU load with `yes > /dev/null &` (twice), then disk load with `dd if=/dev/zero of=/var/tmp/big bs=1M count=1000 oflag=direct` (use `/var/tmp`, which is disk-backed; on Debian 13 and some other recent distros `/tmp` is RAM-backed `tmpfs`, where `oflag=direct` fails with `Invalid argument`; `findmnt /tmp` tells you which you have). Watch `us`, `r` and then `wa`/`bo` respond. Clean up with `kill %1 %2` and `rm /var/tmp/big`.

### 16. Server Networking: Static IPs, DNS Resolvers and Time Sync

The Linux guide's Section 7 explains IP addresses, DNS and DHCP. On servers, the admin's job is narrower: give each server a stable address, make sure it resolves names correctly, and make sure its clock is right. *(The Pro Enough Guide to IP Networking covers subnets, routing and DNS in depth.)*

#### Static IPs on Ubuntu: netplan
Ubuntu Server describes its network in YAML under `/etc/netplan/`. A static configuration:
```yaml
# /etc/netplan/50-static.yaml   (chmod 600)
network:
  version: 2
  ethernets:
    enp1s0:
      dhcp4: false
      addresses: [192.0.2.10/24]
      routes:
        - to: default
          via: 192.0.2.1
      nameservers:
        addresses: [192.0.2.53, 192.0.2.54]
        search: [example.com]
```
```bash
ip -br addr                    # Find your interface name first (enp1s0, ens3, eth0...)
sudo netplan generate          # Syntax check
sudo netplan try               # Apply, and roll back automatically in 120 s unless you confirm
```
`netplan try` is a lifesaver over SSH: if your new config cuts you off, just wait and it reverts. On cloud VMs, leave addressing to DHCP and **cloud-init**, and reserve the IP in the provider's console instead; hand-editing can fight with cloud-init.

#### Static IPs on the Red Hat Family: NetworkManager
```bash
nmcli con show                                        # Connection names (often the interface name)
sudo nmcli con mod enp1s0 ipv4.method manual \
  ipv4.addresses 192.0.2.12/24 ipv4.gateway 192.0.2.1 \
  ipv4.dns "192.0.2.53 192.0.2.54" ipv4.dns-search example.com
sudo nmcli con up enp1s0
```
(`nmtui` is a friendly text menu for the same thing. Run either from the console, not over SSH, if you're changing the address you're connected to.)

#### DNS Resolvers: Who Answers "Where Is db1?"
Ubuntu uses **systemd-resolved**, so `/etc/resolv.conf` points at a local stub (`127.0.0.53`). To see what's really happening:
```bash
resolvectl status              # Which DNS servers each interface uses
resolvectl query db1.example.com
dig +short db1.example.com     # dnsutils / bind-utils package
getent hosts db1               # What the system's resolver (including /etc/hosts) returns
```
Use **internal DNS names** for your servers instead of hard-coding IPs in configs. When `db1` moves, you change one DNS record instead of hunting through twenty files. `/etc/hosts` entries are fine in a pinch but are exactly the kind of thing nobody remembers exists.

#### Time Sync: chrony
Wrong clocks break TLS (certificates look "not yet valid"), Kerberos logins (more than five minutes off and authentication fails), log correlation, and anything with tokens or schedules. Both families now use **chrony** as the time client: Ubuntu made it the default in 25.10 (with authenticated **NTS** time sources turned on), and RHEL has used it for years.
```bash
timedatectl                    # "System clock synchronized: yes" is what you want
chronyc tracking               # Current offset from true time, and stratum
chronyc sources -v             # Which servers it's using and how good they are
```
Point all your servers at the same sources (your provider's time service, a pool, or an internal NTP server) by adding lines like `pool 2.pool.ntp.org iburst` in a file under `/etc/chrony/sources.d/` on Ubuntu or in `/etc/chrony.conf` on the RHEL family, then restart `chrony` (`chronyd` on Red Hat).

> **Try It Yourself (5 mins):** On a lab VM, run `chronyc tracking` and note the "System time" offset. Then run `resolvectl status` (Ubuntu) or `nmcli dev show` (Rocky) and write down which DNS servers it uses and where they came from (DHCP or static).

### 17. Security Hardening I: SSH, Firewalls and fail2ban

Within minutes of getting a public IP, a server starts receiving login attempts from bots. That's normal background noise; you don't need to panic, you need to make the noise irrelevant. Hardening means **removing easy ways in**, starting with the front door.

#### SSH: Keys Only, No Root
On current Ubuntu and RHEL-family systems, `/etc/ssh/sshd_config` includes every file in `/etc/ssh/sshd_config.d/`, and for most settings **the first value sshd reads wins**. Cloud images often drop in a `50-cloud-init.conf` that turns passwords back on, so give your file a low number:
```text
# /etc/ssh/sshd_config.d/10-hardening.conf
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
X11Forwarding no
AllowGroups sudo admins
```
(Use `wheel` instead of `sudo` in `AllowGroups` on the RHEL family, and make sure every person who needs SSH is in one of the listed groups.)
```bash
sudo sshd -t                        # Syntax check; silence means OK
sudo sshd -T | grep -Ei 'passwordauth|permitroot|allowgroups'   # The effective settings
sudo systemctl reload ssh           # "sshd" on the RHEL family
```

> [!WARNING]
> **Keep your current session open while you test.** After reloading sshd, open a *second* terminal and log in fresh. Only close the first one when the second works. If you lock yourself out of a cloud VM, you'll be using the provider's serial console or rebuilding the machine.

#### Firewalls: Default Deny
The rule is simple: **block everything inbound, then allow only what's needed, from where it's needed.** The Linux guide's Section 20 shows `ufw`. A typical web server:
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 80,443/tcp
sudo ufw allow from 192.0.2.20 to any port 9100 proto tcp   # node_exporter, monitoring server only
sudo ufw enable && sudo ufw status numbered
```
The RHEL family uses `firewalld`, which groups rules into zones:
```bash
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=192.0.2.20 port port=9100 protocol=tcp accept'
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```
(Both are front ends to the kernel's **nftables**. In the cloud there's also a provider firewall, the **security group**; use both, as Section 37 explains.)

#### fail2ban: Ban the Noisy Ones
**fail2ban** watches logs for repeated failures and temporarily blocks the offending IPs in the firewall. With password logins already off, brute-forcing SSH can't succeed, but fail2ban still cuts log noise and slows scanners. It's also useful for web logins.
```bash
sudo apt install fail2ban          # dnf install fail2ban (EPEL) on Rocky/Alma
```
```ini
# /etc/fail2ban/jail.local
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
ignoreip = 127.0.0.1/8 192.0.2.0/24

[sshd]
enabled = true
backend = systemd
```
```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd              # Currently banned IPs
sudo fail2ban-client set sshd unbanip 198.51.100.7   # Un-ban someone (maybe you)
```
Put your own office or VPN range in `ignoreip` so a fat-fingered password doesn't ban the whole team.

#### Reduce What's Listening
Every listening service is a door. List them and close any you can't explain:
```bash
sudo ss -tulpn
systemctl list-unit-files --state=enabled --type=service
```
A database that only the app on the same machine uses should listen on `127.0.0.1`, not `0.0.0.0`.

> **Try It Yourself (10 mins):** On a lab VM, add the SSH hardening drop-in, run `sshd -t` and `sshd -T`, reload, and confirm from a second terminal that key login works and `ssh -o PubkeyAuthentication=no user@vm` is refused. Then install fail2ban and check `fail2ban-client status`.

### 18. Security Hardening II: SELinux, AppArmor, auditd and CIS Benchmarks

Section 17 locked the doors. This section adds walls *inside* the house, so a compromised service can't wander everywhere, and a camera that records who did what.

#### Mandatory Access Control: SELinux and AppArmor
Normal Linux permissions are **discretionary**: if a process runs as a user, it can touch everything that user can. **Mandatory access control (MAC)** adds a second, system-wide policy saying what each *program* may do, regardless of user. If attackers break into nginx, the policy still stops nginx from reading `/etc/shadow` or launching a shell.

**SELinux** (RHEL family, on and enforcing by default) labels every file, process and port with a **context**, and the policy says which contexts may interact.
```bash
getenforce                        # Enforcing, Permissive or Disabled
ls -Z /var/www/html               # File labels (httpd_sys_content_t for web content)
ps -eZ | grep nginx               # Process labels
sudo ausearch -m AVC -ts recent   # Recent SELinux denials
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/web(/.*)?"   # Teach SELinux a new web root
sudo restorecon -Rv /srv/web      # Apply the new (or default) labels to files on disk
sudo setsebool -P httpd_can_network_connect on   # Let web servers make outbound connections (reverse proxy)
```
Ninety percent of SELinux problems are files with the wrong label (often because they were `mv`-ed from a home directory instead of copied) or a non-default port or path. `restorecon`, `semanage` and booleans fix them.

**AppArmor** (Ubuntu, Debian, SUSE) uses per-program **profiles** based on file paths, which many people find easier to read.
```bash
sudo aa-status                            # Which profiles are loaded and in which mode
sudo journalctl -k | grep -i apparmor     # Denials
sudo aa-complain /etc/apparmor.d/usr.sbin.foo   # Log instead of block while debugging (apparmor-utils)
sudo aa-enforce  /etc/apparmor.d/usr.sbin.foo   # Back to enforcing
```

> [!CAUTION]
> **Don't disable SELinux to make an error go away.** "Just `setenforce 0`" is the most common bad advice on the internet. It turns off a major layer of protection for every service on the machine. Read the denial (`sudo ausearch -m AVC -ts recent`, and `audit2why` from `policycoreutils-python-utils` explains it in plain English), then fix the label, port or boolean. Use permissive mode only briefly, while diagnosing.

#### auditd: The Security Camera
The **Linux audit system** records security-relevant events in `/var/log/audit/audit.log`: logins, `sudo` use, changes to watched files, specific system calls. Add rules in `/etc/audit/rules.d/`:
```text
# /etc/audit/rules.d/50-local.rules
-w /etc/sudoers -p wa -k sudoers_change
-w /etc/sudoers.d/ -p wa -k sudoers_change
-w /etc/ssh/sshd_config.d/ -p wa -k sshd_change
-w /etc/passwd -p wa -k identity
```
```bash
sudo augenrules --load                 # Load rules from rules.d
sudo ausearch -k sudoers_change -i     # Who changed sudoers, and when?
sudo aureport --login --summary        # Login summary
```
(`auditd` is installed by default on the RHEL family; on Ubuntu, `sudo apt install auditd`.) Ship audit logs off the box too (Section 10), since an attacker with root can edit local ones.

#### CIS Benchmarks: A Checklist Somebody Already Wrote
The **Center for Internet Security (CIS)** publishes free, detailed hardening **benchmarks** for each OS: hundreds of checks such as "ensure password authentication is disabled for SSH" or "ensure auditd is enabled." Many compliance programs reference them. You don't hand-apply hundreds of checks; you scan and fix:
- **OpenSCAP** (`openscap-scanner` plus `scap-security-guide`) scans RHEL-family systems against CIS and other profiles and produces an HTML report.
- **Ubuntu Security Guide (`usg`)**, part of Ubuntu Pro, audits and applies CIS and DISA-STIG profiles on Ubuntu.
- **Lynis** is a free, distro-agnostic audit tool that gives a hardening score and a list of suggestions: `sudo apt install lynis && sudo lynis audit system`.

Treat benchmarks as a menu, not a law: apply what makes sense and document the exceptions.

> **Try It Yourself (10 mins):** On your Rocky VM, run `getenforce` and `ls -Z /var/www` (after `sudo dnf install nginx`). Then run `sudo lynis audit system` on either VM (Lynis is in EPEL for Rocky), read the "Suggestions" section, and pick the three easiest fixes.

### 19. TLS Certificates: Let's Encrypt, certbot and Expiry Monitoring

An expired certificate is one of the most embarrassing outages there is: everything is running perfectly, and every browser shows a full-page security warning. It's also completely preventable.

#### The Thirty-Second Version
A **TLS certificate** proves that a server really is `shop.example.com`, and lets the browser set up an encrypted connection. A **certificate authority (CA)** vouches for it by signing it. Certificates **expire on purpose**, so a stolen key or wrong certificate doesn't stay valid forever. **Let's Encrypt** is a free, automated CA that issues certificates through the **ACME** protocol. **certbot** is the most widely used ACME client on servers.

#### Getting a Certificate with certbot
```bash
sudo apt install certbot python3-certbot-nginx     # Or Certbot's snap, per certbot.eff.org instructions
sudo certbot --nginx -d shop.example.com -d www.shop.example.com
sudo certbot certificates                          # What you have and when each expires
sudo certbot renew --dry-run                       # Test that automatic renewal will work
systemctl list-timers | grep certbot               # The renewal timer
```
The `--nginx` plugin proves you control the domain (the HTTP-01 challenge on port 80), installs the certificate into your nginx config, and sets up renewal. Certificates and keys live under `/etc/letsencrypt/live/<name>/`. For names that aren't reachable from the internet, or for wildcard certificates, use the **DNS-01** challenge with a DNS-provider plugin instead.

To reload the web server after each renewal, add a deploy hook:
```bash
echo -e '#!/bin/sh\nsystemctl reload nginx' | sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

#### Lifetimes Are Shrinking
Let's Encrypt certificates have lasted 90 days, and industry rules are pushing all public certificates shorter. Let's Encrypt has announced a move to **64-day** certificates in February 2027 and **45-day** certificates in February 2028, and the CA/Browser Forum's rules cap public certificates at 47 days from 2029. The lesson: **manual renewal is dead.** Every certificate must renew automatically, and ideally your ACME client should support **ARI** (ACME Renewal Information), which lets the CA tell it when to renew instead of relying on a fixed schedule.

#### Monitor Expiry Anyway
Automation fails quietly: a firewall change blocks port 80, a DNS API token expires, a hook breaks. Let's Encrypt stopped sending expiry reminder emails in 2025, so you need your own check. Options:
- Uptime Kuma's certificate expiry notification (Section 14).
- Prometheus's **blackbox_exporter**, alerting when `probe_ssl_earliest_cert_expiry - time() < 14 * 86400`.
- A quick manual check from anywhere:
```bash
echo | openssl s_client -connect shop.example.com:443 -servername shop.example.com 2>/dev/null \
  | openssl x509 -noout -subject -enddate
```

> **Try It Yourself (5 mins):** Run the `openssl s_client` command above against three sites you use every day. Compare their expiry dates and issuers. Then run `curl -vI https://example.com 2>&1 | grep -E 'expire|issuer'` to see the same thing through `curl`.

### 20. Scheduling and Automation: Scripts That Are Safe to Run Twice

Rule 1 says automate the second time. This section is about writing small automation that doesn't bite you: scripts that run on a schedule, fail loudly, and are safe to run again.

#### cron or systemd Timers?
The Linux guide (Section 23) covers `cron` syntax. As the admin, choose deliberately:

Cron is one line; a timer is two small files (Section 9) but gives you journal logging, catch-up of missed runs, no overlapping runs and one place to see every schedule. Use timers for anything important; cron is fine for quick personal jobs. Wherever cron jobs exist, find them all during an audit (use `sudo`, since user crontab spool directories aren't readable by normal users): `sudo ls /etc/crontab /etc/cron.*/ /var/spool/cron/crontabs/ 2>/dev/null` (`/var/spool/cron/` on Red Hat).

#### The Shape of a Good Admin Script
```bash
#!/usr/bin/env bash
# /usr/local/sbin/db-dump.sh: nightly PostgreSQL dump, keep 7 days
set -euo pipefail
umask 077

DEST=/var/backups/postgres
install -d -m 700 -o postgres -g postgres "$DEST"
exec 9>/run/db-dump.lock
flock -n 9 || { echo "Another dump is running, exiting"; exit 1; }

STAMP=$(date +%F)
TMP="$DEST/shop-$STAMP.dump.tmp"
trap 'rm -f "$TMP"' EXIT
sudo -u postgres pg_dump -Fc -f "$TMP" shop
mv "$TMP" "$DEST/shop-$STAMP.dump"   # Only a complete dump gets the real name
find "$DEST" -name 'shop-*.dump' -mtime +7 -delete
echo "Dump OK: $DEST/shop-$STAMP.dump ($(du -h "$DEST/shop-$STAMP.dump" | cut -f1))"
```
The habits in there:
- **`set -euo pipefail`** stops at the first error instead of plowing on.
- **`umask 077` and `install -d -m 700`** keep database dumps private instead of world-readable under `/var/backups`.
- **A lock** (`flock`) prevents two copies running at once.
- **Write to a temp name, clean up on exit (`trap`), then rename**, so a half-written file is never mistaken for a good one or left behind to fill the disk.
- **Idempotent:** running it twice in a day just overwrites today's dump. Nothing breaks, nothing doubles.
- **Prints what it did**, which lands in the journal when run from a timer.

*(Scripting gets a whole book in the series: the Pro Enough Guide to Bash Scripting goes much deeper.)*

#### Tell Someone When It Fails
A scheduled job that fails silently is worse than no job, because you believe it's working. Two cheap patterns:
- **Dead man's switch / heartbeat:** at the end of a successful run, `curl -fsS https://hc.example.com/ping/<uuid>`. A service such as Healthchecks.io (hosted or self-hosted) or Uptime Kuma's push monitor alerts you when the ping *doesn't* arrive.
- **systemd `OnFailure=`:** add `OnFailure=notify-failure@%n.service` to a unit's `[Unit]` section and write a small template service that sends a message.

> **Try It Yourself (10 mins):** Turn the script above into a version that dumps a directory with `tar` instead of PostgreSQL, run it from a systemd timer every five minutes, and confirm with `journalctl -u` that each run logs "OK." Then make it fail on purpose (point it at a missing directory) and watch `set -e` stop it.

---

## Part 3: Automation and Process

Part 2 was about doing each duty correctly on one server. Part 3 is about doing it *the same way on every server, every time*, and about the habits that let other people (and future you) understand what you did. This is where a sysadmin becomes professional.

### 21. Configuration Management with Ansible: Inventory and Playbooks

Imagine you've hardened SSH on one server by hand. Now do it on fifteen more. Then do it again next year on the replacements. You'll miss one. **Configuration management** tools let you describe how servers *should* look, in files, and apply that description everywhere.

#### Why Ansible
There are several tools (Puppet, Chef, Salt, Ansible), and they're all good. **Ansible** is the friendliest place to start and the most common in small and mid-sized shops because it's **agentless**: it connects over plain SSH and needs only Python on the target, which nearly every Linux server already has. You write **playbooks** in YAML that read almost like a checklist.

```mermaid
flowchart LR
    You["Your laptop or admin box (control node)"] --> Inv["Inventory: which servers"]
    You --> PB["Playbook: desired state"]
    You -->|"SSH"| W["web1"]
    You -->|"SSH"| D["db1"]
    You -->|"SSH"| F["files1"]
```

#### Install and Set Up
Ansible runs on the **control node** (your laptop or an admin VM), not on the servers:
```bash
pipx install --include-deps ansible      # Or: sudo apt install ansible / sudo dnf install ansible-core
ansible --version
mkdir -p ~/infra && cd ~/infra && git init
```
Keep this directory in Git from day one (the Pro Enough Guide to Git & GitHub covers how). Your infrastructure's history becomes `git log`.

#### Inventory: Which Servers
```ini
# ~/infra/inventory.ini
[web]
web1 ansible_host=192.0.2.10

[db]
db1 ansible_host=192.0.2.11

[files]
files1 ansible_host=192.0.2.12

[ubuntu:children]
web
db

[all:vars]
ansible_user=alex
```
```ini
# ~/infra/ansible.cfg
[defaults]
inventory = inventory.ini
```

#### Ad-Hoc Commands: One-Liners Across the Fleet
```bash
ansible all -m ping                                   # Can Ansible reach and run Python on each?
ansible all -a "uptime"                               # Run a command everywhere
ansible all -m ansible.builtin.setup -a "filter=ansible_distribution*"   # Facts: what OS is each?
ansible web -b -m ansible.builtin.service -a "name=nginx state=restarted"  # -b = become root (sudo)
```
Add `-K` if your sudo needs a password (it prompts once).

#### Your First Playbook
```yaml
# ~/infra/baseline.yml
- name: Baseline for every server
  hosts: all
  become: true
  tasks:
    - name: Install admin tools
      ansible.builtin.package:
        name: [htop, sysstat, chrony, vim]
        state: present

    - name: Set timezone to UTC
      community.general.timezone:
        name: UTC

    - name: Make sure chrony is running
      ansible.builtin.service:
        name: "{{ 'chrony' if ansible_os_family == 'Debian' else 'chronyd' }}"
        state: started
        enabled: true
```
```bash
ansible-playbook baseline.yml --check --diff   # Dry run: show what WOULD change
ansible-playbook baseline.yml                   # Apply
ansible-playbook baseline.yml --limit web1      # Just one host
```
The output marks each task `ok` (already correct), `changed` (Ansible fixed it) or `failed`. The **PLAY RECAP** at the end summarizes every host.

> [!TIP]
> **Always `--check --diff` first.** It's the Ansible equivalent of "measure twice, cut once," and it shows you exactly which lines in which files would change.

> **Try It Yourself (15 mins):** On your laptop, install Ansible, write an inventory with your two lab VMs, run `ansible all -m ping`, then run the baseline playbook with `--check --diff` and for real. Run it a second time and notice that every task now says `ok`.

### 22. Ansible Deeper: Idempotence, Templates, Handlers and Roles

That second run, all `ok` and nothing `changed`, is the most important idea in configuration management.

#### Idempotence
An operation is **idempotent** if doing it once or ten times gives the same result. "Make sure line X is in this file" is idempotent; "append line X to this file" is not (run it ten times, get ten lines). Ansible modules describe a **desired state** (`state: present`), check the current state, and change only what's different. That's why you can run the same playbook every day as a safety net: it fixes drift and leaves correct things alone.

The trap: `ansible.builtin.shell` and `command` run whatever you tell them every time, so they're *not* idempotent unless you help. Prefer a real module; when you must use `command`, add `creates:` or `changed_when:` so Ansible knows when it actually did something.

#### Templates and Handlers
**Templates** (Jinja2) let one config file adapt to each host. **Handlers** run only when something changed, so a service restarts only when its config actually changed.
```yaml
# In a playbook
  tasks:
    - name: Deploy SSH hardening
      ansible.builtin.template:
        src: templates/10-hardening.conf.j2
        dest: /etc/ssh/sshd_config.d/10-hardening.conf
        mode: "0644"
        validate: "/usr/sbin/sshd -t -f %s"
      notify: Reload sshd

  handlers:
    - name: Reload sshd
      ansible.builtin.service:
        name: "{{ 'ssh' if ansible_os_family == 'Debian' else 'sshd' }}"
        state: reloaded
```
```jinja
{# templates/10-hardening.conf.j2 #}
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
AllowGroups {{ 'sudo' if ansible_os_family == 'Debian' else 'wheel' }}
```
`validate:` checks the file with `sshd -t` *before* putting it in place, so a typo can never lock you out. (Validating a drop-in alone works because it's a complete, valid config on its own.)

#### Users and Keys from One List
This is the playbook that makes offboarding a one-line change:
```yaml
# group_vars/all.yml
admins:
  - { name: alex, key: "ssh-ed25519 AAAAC3...FAKE-ALEX alex@laptop", state: present }
  - { name: sam,  key: "ssh-ed25519 AAAAC3...FAKE-SAM sam@laptop",   state: present }
  - { name: pat,  key: "",                                           state: absent }
```
```yaml
    - name: Manage admin accounts
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: "{{ 'sudo' if ansible_os_family == 'Debian' else 'wheel' }}"
        append: true
        shell: /bin/bash
        state: "{{ item.state }}"
      loop: "{{ admins }}"

    - name: Install SSH keys
      ansible.posix.authorized_key:
        user: "{{ item.name }}"
        key: "{{ item.key }}"
        exclusive: true
      loop: "{{ admins | selectattr('state', 'equalto', 'present') | list }}"
```
`exclusive: true` removes any key that isn't in your list, which is how stray keys disappear. When someone leaves, change their `state` to `absent` and run the playbook. (`ansible.posix` ships with the full `ansible` package; with bare `ansible-core`, run `ansible-galaxy collection install ansible.posix community.general`.)

#### Roles: Organizing as You Grow
A **role** is a folder that bundles tasks, templates, handlers and default variables for one job, so playbooks stay short:
```text
roles/
  common/        tasks/main.yml  handlers/main.yml  templates/  defaults/main.yml
  webserver/     tasks/main.yml  templates/nginx-site.conf.j2
```
```yaml
# site.yml
- hosts: all
  become: true
  roles: [common]
- hosts: web
  become: true
  roles: [webserver]
```
`ansible-galaxy role init roles/common` creates the skeleton. Ansible Galaxy also hosts thousands of community roles and collections; read their code before trusting them with root.

#### Secrets: Ansible Vault
Never commit passwords or API keys in plain text. **Ansible Vault** encrypts a variables file:
```bash
ansible-vault create group_vars/all/vault.yml       # Opens an editor; saved encrypted
ansible-playbook site.yml --ask-vault-pass
```

> **Try It Yourself (15 mins):** Add the users-and-keys tasks to your lab playbook with two fake users. Run it, then flip one to `state: absent`, run again, and confirm the user is gone on both VMs. Then add a template with a deliberate typo and watch `validate:` refuse to install it.

### 23. Documentation and Runbooks

Rule 2: if it isn't written down, it doesn't exist. Documentation is the least fun part of the job and the part that most separates a professional from a hero. Heroes fix things from memory. Professionals make sure anyone on the team can.

#### What to Write
You don't need a wiki with a hundred pages. You need four kinds of document, each short:

1. **A server page** for every machine: purpose, owner, OS, IP and DNS names, what runs on it, where its backups go, how to restart its services, known quirks.
2. **Runbooks** for routine and emergency procedures: "Restore the database," "Renew the certificate manually," "Rotate the backup password," "Respond to DiskFillingUp."
3. **Checklists** for things with many steps you can't skip: onboarding, offboarding, monthly patching.
4. **Decision records:** a paragraph on *why* something is the way it is ("We use XFS on files1 because…"). Future you will want to "fix" it otherwise.

#### Anatomy of a Good Runbook
```markdown
# Runbook: DiskFillingUp on any server
**Alert means:** a filesystem is over 90% full for 15 minutes.
**Impact if ignored:** at 100%, writes fail; databases and logging can crash.
**Urgency:** ticket (same day), page if over 97%.

1. Log in and confirm: `df -h`
2. Find the biggest directories: `sudo du -xh / --max-depth=2 | sort -h | tail -15`
3. Common culprits and safe fixes:
   - Journal too big: `sudo journalctl --vacuum-size=500M`
   - Old backups in /var/backups: check retention in /usr/local/sbin/db-dump.sh
   - Deleted-but-open files: `sudo lsof +L1` (restart the owning service)
4. If none apply, grow the disk (Runbook: Grow a disk) and open a ticket.
5. Note what you found in the ticket.
**Last tested:** 2026-11-14 by alex
```
Good runbooks are **copy-pasteable**, start with what the alert *means*, say how bad it is, and carry a "last tested" date. A runbook nobody has followed in two years is fiction.

#### Where to Keep It
Somewhere searchable, versioned, and **reachable when your infrastructure is down**. Markdown files in the same Git repo as your Ansible code are excellent for a small team. A wiki (Confluence, BookStack, Wiki.js, Notion) is fine too. Just make sure the "how to restore the wiki" runbook doesn't live only inside the wiki.

> [!NOTE]
> **Write as you work.** The best time to write a runbook is *while* you do the task for the first time, with a scratch file open beside your terminal. Paste each command as you run it. Cleaning that up takes ten minutes; reconstructing it a month later takes an afternoon.

> **Try It Yourself (10 mins):** Write a server page for one of your lab VMs using the fields above. Then write a runbook for "the lab VM's disk is full" and test it by creating a large file on disk with `fallocate -l 2G /var/tmp/fill` (not `/tmp`, which may be RAM-backed `tmpfs`; check with `findmnt /tmp`) and following your own steps — then remove `/var/tmp/fill`.

### 24. Change Management and Maintenance Communication

Most outages aren't caused by hardware or attackers. They're caused by **changes**: a config edit, an update, a "quick fix." Change management sounds bureaucratic, but at its core it's three questions and a message.

#### The Three Questions (Rule 4)
Before any production change, write down:
1. **What** am I changing, and why?
2. **How will I know it worked?** (A specific check: "the site returns 200 and the login page loads.")
3. **How do I roll back?** (A specific action: "restore the snapshot," "revert the Git commit and re-run the playbook.")

Add **when** (inside a maintenance window?) and **who's affected**, and you have a change request. In a small team, a ticket or a post in a `#changes` chat channel is plenty. Big organizations add a **CAB** (change advisory board) that reviews risky changes; the principle is the same.

#### Standard, Normal and Emergency Changes
- **Standard changes** are pre-approved, low-risk and routine (monthly patching via the runbook). Just do them and log them.
- **Normal changes** need a quick review by someone else (a new service, a firewall rule, a disk migration).
- **Emergency changes** happen during an incident to restore service. Do what's needed, then write it up afterward.

#### Communicating Maintenance
People forgive planned downtime. They don't forgive surprises. Announce it early, remind them, and close the loop:
```text
Subject: Planned maintenance: shop.example.com, Tue 9 Dec, 06:00–06:30 UTC

What: Security updates and a reboot of the web and database servers.
Impact: The online shop will be unavailable for up to 10 minutes during the window.
Why: Monthly patching, including a kernel security fix.
Contact: #it-help or alex (on duty during the window).
We'll post here when it's done.
```
Then, afterward: *"Maintenance complete at 06:18 UTC. Everything is back up. Thanks for your patience."* That last message takes ten seconds and builds a surprising amount of trust.

> [!TIP]
> **Freeze periods are a feature.** Agree on times you *won't* make changes: the week of a big sale, the last days of a financial quarter, the Friday before a holiday. "No changes on Friday afternoon" exists for a reason.


### 25. Inventory and Asset Tracking

You can't patch, back up, monitor or secure what you don't know exists. Every security framework starts with "know your assets" for a reason: the server everyone forgot is the one that gets compromised.

#### What to Track
For each asset (physical server, VM, cloud instance, network device, domain name, certificate, SaaS account):

| Field | Example |
| :--- | :--- |
| Name and purpose | `db1`, PostgreSQL for the online shop |
| Owner (person or team) | alex / IT |
| Location | Cloud provider + region, or rack and room |
| OS and version, end-of-support date | Ubuntu 26.04 LTS, standard support to 2031 |
| IPs and DNS names | 192.0.2.11, db1.example.com |
| Backed up? Monitored? | Yes (restic nightly), Yes (Prometheus) |
| Licenses and renewals | Domain renews 2027-03-02, support contract ID |
| Criticality | High: shop is down without it |

A spreadsheet is a perfectly good start. As you grow, tools like **NetBox** (a popular open-source source of truth for infrastructure), **Snipe-IT** (hardware and license tracking) or **GLPI** take over. The goal is one place that's **actually up to date**.

#### Keep It Honest with Automation
Hand-maintained inventories drift. Cross-check them against reality:
```bash
ansible all -m ansible.builtin.setup -a "filter=ansible_distribution*" --tree /tmp/facts   # OS of every host
ansible all -a "systemctl list-units --type=service --state=running --no-legend" > services.txt
```
Your cloud provider's CLI can list every instance and disk in every region (Section 37), and a periodic scan of your own address ranges with `nmap` (on networks you're authorized to scan) finds devices nobody wrote down.

#### Don't Forget the Non-Servers
Domain names, DNS hosting, TLS certificates, the email provider, the password manager, SaaS admin accounts and the company's cloud billing account are all assets. Domain expiry in particular has taken down companies much larger than yours. Put renewal dates in a shared calendar with reminders a month ahead.

> **Try It Yourself (10 mins):** Build a one-sheet inventory of every device and account in your own life that you "administer": laptop, phone, router, email, domain names, cloud storage. Fill in owner, OS/version, backed up?, and renewal date. Note anything with no backup or an unknown version.

### 26. Incident Handling and Postmortems

Things will break. What defines a good admin isn't never having incidents; it's handling them calmly and making sure the same one doesn't happen twice.

#### During the Incident
1. **Acknowledge** the alert so others know someone is on it.
2. **Assess impact:** who is affected, how badly? This sets the urgency.
3. **Communicate early:** "We're aware the shop is down and are investigating. Next update in 30 minutes." Then keep that promise, even if the update is "still investigating."
4. **Mitigate first, diagnose second.** Restore service by the fastest safe route (roll back the change, restart the service, fail over, restore from backup). The root cause can wait until users are back.
5. **Keep a timeline** in the incident channel or a text file: timestamps, what you saw, what you tried. You'll need it for the postmortem, and memory is unreliable under stress.
6. **Declare it resolved** when service is restored and confirmed, and say so publicly.

```mermaid
sequenceDiagram
    participant Mon as Monitoring
    participant You as On-call admin
    participant Users as Users / stakeholders
    Mon->>You: Alert: InstanceDown web1
    You->>Mon: Acknowledge
    You->>Users: "Investigating, next update 30 min"
    You->>You: Mitigate (rollback / restart / restore)
    You->>Users: "Service restored, monitoring"
    You->>Users: Postmortem within a week
```

For bigger incidents with several people, assign an **incident commander**: one person who coordinates, decides and communicates, while others do the hands-on work. Even with two people, splitting "fixing" from "talking" helps enormously.

#### The Blameless Postmortem
After any significant incident, write a **postmortem** (also called an incident review). **Blameless** means you assume everyone acted reasonably given what they knew, and look for the *system* weaknesses that let a reasonable action cause harm. "Alex ran the wrong command" is not a root cause. "The command for staging and production differed by one character and nothing asked for confirmation" is.

A simple template:
- **Summary:** what happened, impact, duration.
- **Timeline:** from the first sign to full recovery, with timestamps.
- **Root cause and contributing factors:** usually several.
- **What went well / what went poorly / where we got lucky.**
- **Action items:** specific, with owners and dates ("Add disk alert at 80% on db1, alex, Dec 12").

The action items are the point. A postmortem without follow-through is a ritual.

> **Try It Yourself (10 mins):** Write a short blameless postmortem for a time something of yours broke (a laptop that died without a backup, a homework file overwritten, a missed deadline). Find at least two contributing factors and one action item that would actually prevent a repeat.

### 27. Capacity Planning

Capacity planning is the art of buying (or resizing) things *before* you run out, without buying far more than you need. It's how you avoid both the 3 AM disk-full page and the finance team asking why the cloud bill doubled.

#### The Basic Method
1. **Measure** current usage of each resource (CPU, memory, disk, network, plus app-level things like database connections) over weeks, not minutes. Your Prometheus history is exactly this.
2. **Find the trend.** Disk usage usually grows steadily; CPU often follows business growth and seasonal peaks.
3. **Project** when you'll hit a threshold (say 80%), and compare that with how long it takes to add capacity (minutes in the cloud, weeks for hardware).
4. **Act** with margin: order hardware or schedule the resize well before the projected date.

Prometheus can do the projection for you. This alert fires when a filesystem is predicted to be full within four days, based on the last six hours of growth:
```yaml
      - alert: DiskWillFillIn4Days
        expr: predict_linear(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"}[6h], 4 * 86400) < 0 and node_filesystem_readonly == 0
        for: 1h
        labels: { severity: ticket }
```

#### Headroom and Peaks
Plan for **peaks**, not averages. A shop that averages 20% CPU might hit 90% on Black Friday. Keep **headroom** (often 30–50% on critical resources) so you can absorb a spike or the loss of one server. If you have two web servers, each should be able to carry the full load alone, or losing one becomes an outage.

#### Right-Sizing in the Cloud
In the cloud, capacity planning works in both directions: oversized instances waste money every hour. Review instances quarterly, look at their actual peak usage, and resize down where it's safe (Section 37 covers cost control).


---

## Part 4: Your First Month Owning a Small Company's Servers

Time to put it all together. Here's the setup for the next eight sections:

You've just joined **Lumen & Ladle**, a 40-person company that sells kitchenware online. The previous admin, Pat, left last week. The handover was a sticky note: *"3 servers. Password is in the drawer. Good luck."* Your manager wants "the servers to be in good shape" by the end of the month. Here's what you inherit:

| Server | OS | Role | Address |
| :--- | :--- | :--- | :--- |
| `web1` | Ubuntu 26.04 LTS | nginx + the shop app at `shop.example.com` | 192.0.2.10 |
| `db1` | Ubuntu 26.04 LTS | PostgreSQL for the shop | 192.0.2.11 |
| `files1` | Rocky Linux 10 | Office file share; you'll add backups and monitoring here | 192.0.2.12 |

Each section is one step in the month, with the problem, the commands and **what you'll see**. *(Outputs are trimmed examples; your details will differ. Build three VMs in your lab and follow along.)*

### 28. Day 1–2: The Handover and the Inventory

**The problem:** You don't know what you own. Before changing anything, find out what's there. Changing things you don't understand is how week one becomes an outage.

**Step 1: Get proper access.** Ask your manager to confirm in writing (an email is fine) that you're now responsible for these servers. Then log in with the password from the drawer, *immediately* create your own account with your SSH key and `sudo` (Section 5), and confirm you can log in with it.

**Step 2: Survey each server.** Same commands on all three, results pasted into a server page (Section 23):
```bash
hostnamectl                                   # OS, kernel, VM or physical
uptime                                        # How long since the last reboot?
lsblk -f && df -h                             # Disks and free space
free -h && nproc                              # Memory and CPUs
sudo ss -tulpn                                # What's listening, and on which addresses?
systemctl list-units --type=service --state=running --no-legend | awk '{print $1}'
systemctl --failed                            # Anything already broken?
sudo ls /etc/crontab /etc/cron.*/ /var/spool/cron/crontabs/ /var/spool/cron/ 2>/dev/null; systemctl list-timers --no-pager
```
```text
web1: up 412 days                                 <- no reboots for over a year
db1:  /dev/vda1  40G  34G  4.1G  90% /            <- disk is filling
db1:  tcp LISTEN 0.0.0.0:5432 users:(("postgres"...)) <- database open to every network
files1: smb, cron job "backup.sh" (last run: unknown)
```

**Step 3: Write the risk list.** Nothing gets fixed yet. You write it down and rank it:
1. `db1` disk at 90% (could fail this week).
2. No known-good backups (could lose the business).
3. Over a year without reboots: kernel patches not applied.
4. PostgreSQL listening on all interfaces.
5. Unknown accounts and keys (next section).
6. No monitoring at all.

Share that list with your manager. It shows you understand the situation, and it turns "make it good" into a plan everyone can see.

> [!TIP]
> **Fix the fire, not the furniture.** The `db1` disk is the only thing that can't wait a few days. Follow the DiskFillingUp runbook steps (Section 23): here, `du` shows 20 GB of uncompressed nightly dumps from 2024 in `/var/backups`. You copy the most recent one to `files1`, delete the rest, and add "fix dump retention" to the backup week.

### 29. Week 1: Access Cleanup

**The problem:** Pat still has an account, and nobody knows who else can log in.

**Step 1: Who has accounts and sudo?**
```bash
awk -F: '$3 >= 1000 && $3 < 65000 {print $1}' /etc/passwd
getent group sudo        # wheel on files1
sudo lastlog | grep -v "Never logged in"     # lastlog2 on some newer systems
```
```text
alex, pat, deploy, intern2023, contractor-jo
sudo:x:27:pat,intern2023,alex
```

**Step 2: Who has keys?** Run the `authorized_keys` audit from Section 6 on every server:
```text
== /home/pat/.ssh/authorized_keys      pat@macbook, pat@home-pc
== /home/deploy/.ssh/authorized_keys   ci@builder, pat@macbook       <- Pat's key on a shared account!
== /root/.ssh/authorized_keys          (no comment)                  <- unknown key that can log in as root
```

**Step 3: Act, in the right order.** Ask your manager which people and contractors are still active. Then:
```bash
sudo usermod -L -e 1 pat && sudo usermod -L -e 1 intern2023 && sudo usermod -L -e 1 contractor-jo
sudo pkill -KILL -u pat; sudo pkill -KILL -u intern2023; sudo pkill -KILL -u contractor-jo
sudo gpasswd -d intern2023 sudo
sudo sed -i '/pat@macbook/d' /home/deploy/.ssh/authorized_keys
# Check whether the unknown root key is still in use before removing it (see the caution below):
sudo grep -r "Accepted publickey for root" /var/log/auth.log* 2>/dev/null | tail -5
# Once Section 31 replaces the old backup job, back up and clear /root/.ssh/authorized_keys:
# sudo cp /root/.ssh/authorized_keys /root/authorized_keys.removed.$(date +%F) && sudo truncate -s 0 /root/.ssh/authorized_keys
```

**Step 4: Close the front door.** Deploy the SSH hardening drop-in from Section 17 on each server (keep a second session open), turn on a default-deny firewall that allows only SSH and HTTPS on `web1` and only SSH plus the specific internal ports on the others, then change the password from the drawer and store it in the company password manager. Shred the sticky note.

**Step 5: Check the shared credentials.** Pat knew the database password, the DNS provider login and the cloud console. List every shared secret in the risk list and rotate them over the next weeks, starting with anything reachable from the internet. Turn on MFA for the cloud console and DNS provider today.

> [!CAUTION]
> **That unknown root key might be load-bearing.** Before removing a key you don't recognize, check whether something uses it: `sudo grep -r "Accepted publickey" /var/log/auth.log*` (or `journalctl -u ssh | grep Accepted`) shows which keys logged in recently and from where. Here it was the old backup job from `files1`. You'll replace that job in Section 31, so note it and remove the key once the new backups work.

### 30. Week 1–2: Patching Without Drama

**The problem:** `web1` hasn't rebooted in 412 days, and nobody knows what's pending.

**Step 1: Measure.**
```bash
apt list --upgradable 2>/dev/null | wc -l        # On web1 and db1
cat /var/run/reboot-required.pkgs
sudo dnf updateinfo summary                      # On files1
```
```text
63
linux-image-...
Important Security notice(s): 7
```

**Step 2: Snapshot, announce, patch the least important server first.** Take provider snapshots of all three disks. Send the maintenance notice (Section 24) for Tuesday 06:00. On Monday evening, patch `files1` (least customer-facing):
```bash
sudo dnf upgrade -y && {
  sudo dnf needs-restarting -r || { [ $? -eq 1 ] && sudo systemctl reboot; }
}
```
Tuesday morning it's healthy, so in the window you patch `db1`, then `web1`:
```bash
sudo apt update && sudo apt full-upgrade -y
[ -f /var/run/reboot-required ] && sudo systemctl reboot
```

**Step 3: Verify after each reboot.**
```bash
systemctl --failed
uname -r
curl -sI https://shop.example.com | head -1      # From your laptop
```
```text
0 loaded units listed.
HTTP/2 200
```

**Step 4: Make it automatic from now on.** Turn on `unattended-upgrades` (security only, no auto-reboot) on the Ubuntu servers and `dnf-automatic` with `upgrade_type = security` on `files1` (Section 8). Put a recurring monthly window in the calendar for the reboots and non-security updates. Post "Maintenance complete."

**Works with:** snapshots (Section 12) as the rollback plan, change communication (Section 24), and soon Ansible, which will do Step 4 for you (Section 33).

### 31. Week 2: Backups and a Tested Restore

**The problem:** `files1` runs a cron job called `backup.sh`. Does it work? You check: it `rsync`s `web1:/var/www` over the unknown root key to a folder on `files1`. No database, no off-site copy, nothing outside the building. Strictly speaking, that's one copy of one part of the business.

**The plan (3-2-1):**
- **Database:** nightly `pg_dump` on `db1` with retention (the Section 20 script on a systemd timer).
- **Copy 2:** restic backs up each server to an **append-only** `rest-server` on `files1`.
- **Copy 3, off-site:** restic also backs up to S3-compatible object storage with object lock in another region.

**Step 1: The local repository server on `files1`.** `rest-server` (from the restic project) serves repositories over HTTP. Run it in append-only mode, so servers can add backups but never delete them:
```bash
# On files1 (rest-server release binary from the restic project, or its container image)
sudo mkdir -p /srv/restic
sudo htpasswd -B -c /srv/restic/.htpasswd web1    # httpd-tools package (-c creates the file)
sudo htpasswd -B /srv/restic/.htpasswd db1        # No -c here, or it overwrites web1
rest-server --path /srv/restic --append-only --private-repos --listen :8000
```
Run that from a systemd unit (Section 9), put TLS in front of it or keep it on the private network, and allow port 8000 only from your servers.

**Step 2: Back up each server.** On `db1`:
```bash
sudo tee /etc/restic.env >/dev/null <<'CONF'
RESTIC_REPOSITORY=rest:http://db1:CHANGE-ME-FAKE@files1.example.com:8000/db1
RESTIC_PASSWORD_FILE=/root/.restic-pass
CONF
sudo chmod 600 /etc/restic.env
sudo sh -c 'set -a; . /etc/restic.env; restic init; restic backup /etc /var/backups/postgres'
```
Wrap the backup command in a `.service` + `.timer` pair that runs after the nightly dump, with a heartbeat ping at the end (Section 20). Repeat on `web1` for `/etc` and `/var/www`. Because the servers can't prune, retention (`restic forget --prune`) runs **on `files1`** against the repositories directly.

**Step 3: The restore drill.** This is the step that matters. Spin up a throwaway VM, `scratch1`, and restore the database there:
```bash
# Copy /etc/restic.env (chmod 600) or export RESTIC_REPOSITORY/RESTIC_PASSWORD_FILE rather than putting passwords on the CLI
sudo sh -c 'set -a; . /etc/restic.env; restic restore latest --target /tmp/r'
sudo -u postgres createdb shop_restore
# Pass one specific dump file — pg_restore rejects multiple files, and shop-*.dump expands to 7 days of dumps
sudo -u postgres pg_restore -d shop_restore /tmp/r/var/backups/postgres/shop-2026-12-08.dump
sudo -u postgres psql -d shop_restore -c "select count(*) from orders;"
```
```text
 count
-------
 48211
```
Compare that number with production. Time the whole thing: **38 minutes** from "start" to "queries work." Write it in the runbook as the RTO, and note the RPO: up to 24 hours of orders, since dumps are nightly. Tell your manager both numbers. If losing a day of orders is unacceptable, that's a business decision about money (more frequent dumps, or PostgreSQL's continuous WAL archiving), and now they can make it.

**Step 4: Retire the old job.** Disable Pat's `backup.sh` cron job and remove that root key from `web1`. Delete `scratch1`.

> [!IMPORTANT]
> **Put a restore drill on the calendar.** Monthly for a single file, quarterly for the full database. The day you need a restore is the worst day to discover the backup password was wrong.

### 32. Week 3: Monitoring

**The problem:** Right now, you find out the shop is down when a customer emails.

**Step 1: Outside-in first.** On a tiny VM at a *different* provider (so it survives an outage of yours), run Uptime Kuma (Section 14) and add:
- HTTPS check for `https://shop.example.com` every 60 seconds, alerting after 2 failures.
- A keyword check that the page contains "Add to cart" (a 200 response with an error page is still down).
- Certificate expiry notification at 14 days.
- Push monitors for each nightly backup heartbeat.
Notifications go to the IT chat channel and your phone.

**Step 2: Inside-out metrics.** Install `prometheus-node-exporter` on `web1` and `db1`, and `node_exporter` on `files1`, allowing port 9100 only from `files1` (192.0.2.12). On `files1`, run Prometheus, Alertmanager and Grafana, with the scrape config and the `InstanceDown`, `DiskFillingUp` and `DiskWillFillIn4Days` rules from Sections 14 and 27. Add a PostgreSQL exporter on `db1` later.

**Step 3: Route alerts by severity.** A minimal Alertmanager config:
```yaml
route:
  receiver: chat
  group_by: [alertname, instance]
  routes:
    - matchers: [severity="page"]
      receiver: phone
receivers:
  - name: chat
    webhook_configs: [{ url: "https://chat.example.com/hooks/FAKE-WEBHOOK" }]
  - name: phone
    webhook_configs: [{ url: "https://ntfy.example.com/lumen-oncall" }]
```
Check it with `amtool check-config /etc/prometheus/alertmanager.yml`.

**Step 4: Test the alerts.** Stop node_exporter on `db1` and wait for `InstanceDown`. Then `fallocate -l` a big file on a lab copy to trigger `DiskFillingUp`. An alert you've never seen fire is an alert you can't trust. Write a runbook for each alert (Section 23) and link it from the alert's annotations.

**Works with:** the heartbeat pings from Section 31, the certificate check for Section 34, and Grafana's history for capacity planning (Section 27). And who monitors the monitor? Prometheus can't alert about its own death, so Uptime Kuma also checks Prometheus's web port on `files1`.

### 33. Week 3: An Ansible Baseline for Three Servers

**The problem:** You've fixed things by hand on three servers in slightly different ways. Next month someone will add a fourth. Capture everything in code so every server gets the same baseline, and so drift gets fixed automatically.

The repository (`~/infra`, in Git):
```text
infra/
  ansible.cfg
  inventory.ini                # web1, db1, files1 (Section 21)
  site.yml
  group_vars/all.yml           # admins list, allowed monitoring IP
  roles/common/
    tasks/main.yml
    tasks/users.yml
    templates/10-hardening.conf.j2
    handlers/main.yml
```
The heart of `roles/common/tasks/main.yml`, combining what you did in Weeks 1–3:
```yaml
- name: Admin users and keys
  ansible.builtin.include_tasks: users.yml          # The users/keys tasks from Section 22

- name: SSH hardening
  ansible.builtin.template:
    src: 10-hardening.conf.j2
    dest: /etc/ssh/sshd_config.d/10-hardening.conf
    mode: "0644"
    validate: "/usr/sbin/sshd -t -f %s"
  notify: Reload sshd

- name: Automatic security updates (Ubuntu)
  ansible.builtin.copy:
    dest: /etc/apt/apt.conf.d/20auto-upgrades
    content: |
      APT::Periodic::Update-Package-Lists "1";
      APT::Periodic::Unattended-Upgrade "1";
    mode: "0644"
  when: ansible_os_family == "Debian"

- name: Automatic security updates (RHEL family)
  when: ansible_os_family == "RedHat"
  block:
    - ansible.builtin.dnf: { name: dnf-automatic, state: present }
    - ansible.builtin.lineinfile:
        path: /etc/dnf/automatic.conf
        regexp: "^{{ item.key }} ="
        line: "{{ item.key }} = {{ item.value }}"
      loop:
        - { key: upgrade_type, value: security }
        - { key: apply_updates, value: "yes" }
    - ansible.builtin.service: { name: dnf-automatic.timer, state: started, enabled: true }

- name: Monitoring agent
  ansible.builtin.package:
    name: "{{ 'prometheus-node-exporter' if ansible_os_family == 'Debian' else 'node_exporter' }}"
    state: present

- name: Ensure journald drop-in directory exists
  ansible.builtin.file:
    path: /etc/systemd/journald.conf.d
    state: directory
    mode: "0755"

- name: Persistent, capped journal
  ansible.builtin.copy:
    dest: /etc/systemd/journald.conf.d/50-local.conf
    content: "[Journal]\nStorage=persistent\nSystemMaxUse=1G\n"
    mode: "0644"
  notify: Restart journald
```
*(On `files1`, `node_exporter` comes from a third-party repository or a release binary, since it isn't in the base Rocky repos; handle that with a small extra task, and add `ansible.builtin.service` tasks to start it.)*

Roll it out safely:
```bash
ansible-playbook site.yml --check --diff --limit files1   # Look at the diff
ansible-playbook site.yml --limit files1                  # Least important server first
ansible-playbook site.yml                                 # Then everyone
ansible-playbook site.yml                                 # Run again: should be all "ok", zero "changed"
```
```text
PLAY RECAP
db1     : ok=14  changed=0  unreachable=0  failed=0
files1  : ok=15  changed=0  unreachable=0  failed=0
web1    : ok=14  changed=0  unreachable=0  failed=0
```
That `changed=0` on the second run proves your baseline is idempotent. Schedule a weekly `--check` run and alert if anything shows `changed`: that's **drift**, meaning someone changed a server by hand.

> **Try It Yourself (20 mins):** Build this role against your lab VMs. Then, on one VM, manually set `PasswordAuthentication yes` in a new file `/etc/ssh/sshd_config.d/05-oops.conf`. Does your playbook catch it? (It won't, since it only manages its own file.) Add a task that finds and removes unknown files in that directory, and think about where "manage everything" should stop.

### 34. Week 4: A Certificate Renewal

**The problem:** Uptime Kuma sends a warning: *the certificate for `shop.example.com` expires in 13 days.* Automatic renewal is supposed to handle this. Something's wrong.

**Step 1: Look at what certbot thinks.**
```bash
sudo certbot certificates
systemctl list-timers | grep certbot
sudo journalctl -u certbot --since "-30 days" | tail -20
```
```text
Certificate Name: shop.example.com
    Expiry Date: 2026-12-27 (VALID: 13 days)
Failed to renew certificate shop.example.com with error: ... Timeout during connect (likely firewall problem)
```

**Step 2: Reproduce it safely.**
```bash
sudo certbot renew --dry-run
sudo ufw status
```
```text
Status: active
443/tcp    ALLOW   Anywhere
22/tcp     ALLOW   Anywhere
```
Port 80 is missing. In Week 1 you tightened the firewall and allowed only HTTPS, but the HTTP-01 challenge needs port 80. That's your change, so it's your fix (blamelessly).

**Step 3: Fix and verify.**
```bash
sudo ufw allow 80/tcp              # nginx redirects normal visitors to HTTPS anyway
sudo certbot renew --dry-run       # "Congratulations, all simulated renewals succeeded"
sudo certbot renew                 # Renew now rather than waiting for the timer
echo | openssl s_client -connect shop.example.com:443 -servername shop.example.com 2>/dev/null | openssl x509 -noout -enddate
```
```text
notAfter=Mar 13 06:41:09 2027 GMT
```
(The deploy hook from Section 19 reloaded nginx, so the new certificate is already being served.)

**Step 4: Close the loop.** Add `80/tcp` to the Ansible firewall role for the `web` group with a comment explaining *why*, add a line to the certificate runbook, and note it in the week's change log. With lifetimes shrinking toward 45 days (Section 19), a renewal failure leaves less slack every year, which is exactly why the 14-day alert exists.

### 35. Week 4: The Outage

**The problem:** Thursday, 10:42. Your phone buzzes: *Uptime Kuma: shop.example.com DOWN (HTTP 502).* Thirty seconds later, Prometheus: nothing (all instances up). Customers are getting an error page.

**10:43: Acknowledge and announce.** In the company chat: *"The online shop is showing errors. I'm on it. Next update by 11:15."*

**10:44: Inside out, on `web1`.**
```bash
systemctl status nginx myshop --no-pager | grep -E 'Active|●'
journalctl -u myshop -n 30 --no-pager
```
```text
● nginx.service   Active: active (running)
● myshop.service  Active: active (running)
myshop: ERROR could not connect to database: FATAL: remaining connection slots are reserved for roles with the SUPERUSER attribute
```
nginx is fine; it returns 502 because the app can't talk to the database. The problem is on `db1`.

**10:47: On `db1`.**
```bash
df -h / && uptime
sudo -u postgres psql -c "select usename, state, count(*) from pg_stat_activity group by 1,2 order by 3 desc;"
```
```text
/dev/vda1  40G  22G  18G  55% /
load average: 1.10, 0.95, 0.80
 usename  |        state        | count
----------+---------------------+-------
 reports  | idle in transaction |    92
 shop     | active              |     6
```
Ninety-two idle connections from a `reports` user are eating every slot. Your inventory says the finance team's reporting tool uses that account, and the change log shows they upgraded it this morning.

**10:52: Mitigate first.** End the stuck sessions, and stop it happening again for now:
```bash
sudo -u postgres psql -c "select pg_terminate_backend(pid) from pg_stat_activity where usename='reports' and state='idle in transaction';"
sudo -u postgres psql -c "alter role reports connection limit 10;"
```
```text
myshop: connected to database
Uptime Kuma: shop.example.com UP (200)
```

**10:55: Communicate.** *"The shop is back as of 10:53. Cause: a reporting tool held all database connections. We've limited it and are following up with finance. Full write-up next week."* Then phone the finance lead (don't just email) to explain before they find out their reports stopped.

**The following week: the postmortem (Section 26).** Blameless summary: the tool's upgrade changed its connection handling; the database had no per-user limits; no alert watched connection usage; the reporting user shared a database with the shop. Action items, each with an owner and a date:
1. Keep `reports` limited to 10 connections, set in Ansible so it can't drift (alex, Dec 19).
2. Add a PostgreSQL exporter and an alert at 80% of `max_connections` (alex, Dec 19).
3. Set `idle_in_transaction_session_timeout` for the `reports` role (alex + finance, Jan 9).
4. Longer term: point reporting at a read replica (proposal to manager, Jan).

Downtime: 11 minutes. Found by monitoring you set up two weeks earlier, rather than by an angry customer. That's what a good first month looks like: not zero incidents, but fast, calm, well-communicated ones that make the system stronger.

> **Try It Yourself (20 mins):** Recreate a mini version: on a lab VM, install PostgreSQL, set `max_connections = 20` in `postgresql.conf`, restart, and use up every slot with 20 sleeping sessions from a loop like `for i in $(seq 20); do psql -c "select pg_sleep(600)" & done` (as a user who can connect). Try to connect, read the error, and fix it with `pg_terminate_backend`. Then kill the loop.

---

## Part 5: Beyond Linux, and the Long Game

Your first month is done. Part 5 widens the view: the Windows servers you'll almost certainly meet, the cloud consoles where more and more "servers" live, how to survive being on call, and a playbook for the problems you'll see most.

### 36. Windows Server and Active Directory Basics

Even in Linux-first companies, there's usually Windows somewhere: the domain controller that runs everyone's logins, a file server, an accounting app that only runs on Windows. You don't need to be a Windows expert, but you need to find your way around without fear.

#### Active Directory in One Picture
**Active Directory Domain Services (AD DS)** is Microsoft's directory: the "front desk" from Section 7 for Windows networks. It stores users, groups and computers, authenticates logins with Kerberos, and pushes settings to machines.

```mermaid
flowchart TD
    F["Forest (security boundary)"] --> D["Domain: corp.example.com"]
    D --> DC1["Domain controller DC1"]
    D --> DC2["Domain controller DC2"]
    D --> OU1["OU: Staff"]
    D --> OU2["OU: Servers"]
    OU1 --> U["Users and groups"]
    OU2 --> C["Computer accounts"]
    GPO["Group Policy Objects"] -.->|"linked to"| OU1
    GPO -.->|"linked to"| OU2
```

- **Domain:** a collection of users and computers sharing one directory, named like a DNS domain (`corp.example.com`). Use a subdomain of a domain you own, never a made-up `.local`.
- **Domain controller (DC):** a Windows Server running AD DS. **Always have at least two**: if your only DC dies, nobody can log in. AD also depends heavily on DNS, which DCs usually provide.
- **Forest:** the top container for one or more domains; small companies have one forest with one domain.
- **Organizational Unit (OU):** a folder inside the domain for organizing objects (Staff, Servers, Laptops). OUs are where you **link Group Policy** and **delegate** admin rights.
- **Group Policy Object (GPO):** a bundle of settings (password policy, screen lock, mapped drives, firewall rules, software restrictions) applied to the users or computers in an OU.
- **Microsoft Entra ID** (formerly Azure AD) is the *cloud* identity service behind Microsoft 365. It's not the same thing as AD DS; many companies sync their on-premises AD into Entra ID.

#### PowerShell Essentials
Modern Windows administration is done in **PowerShell**, whose commands are `Verb-Noun` and pass *objects* (not text) down the pipeline. These work in Windows PowerShell 5.1 and PowerShell 7 (the AD commands need the RSAT ActiveDirectory module, which is on DCs and installable on admin workstations):
```powershell
Get-Command -Noun Service                                 # Discover commands
Get-Help Get-ADUser -Examples                             # Built-in examples
Get-Service | Where-Object Status -eq 'Stopped' | Select-Object -First 5
Restart-Service -Name Spooler
Get-WinEvent -LogName System -MaxEvents 20                # Event Viewer from the shell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5   # Recent updates
Test-NetConnection db1.example.com -Port 5432             # Can this machine reach a port?

# Active Directory
Get-ADUser -Filter "Enabled -eq 'True'" -Properties LastLogonDate | Sort-Object LastLogonDate | Select-Object -First 10 Name, LastLogonDate
New-ADUser -Name "Alex Rivera" -SamAccountName alex -Path "OU=Staff,DC=corp,DC=example,DC=com" -Enabled $true -AccountPassword (Read-Host -AsSecureString "Password")
Disable-ADAccount -Identity pat                           # Offboarding, step one
Get-ADGroupMember "Domain Admins"                         # Audit this list regularly
Enter-PSSession -ComputerName files2                      # Remote shell, like SSH
```
On a client, `gpupdate /force` re-applies Group Policy and `gpresult /r` shows which GPOs actually applied, which is the first thing to check when "the policy isn't working."

#### Admin Habits That Transfer (and Some That Don't)
- **Separate admin accounts:** use `alex` for email and browsing, and `adm-alex` for administration. Never browse the web as a Domain Admin. Keep the Domain Admins group tiny.
- **Patching:** Windows Update for Business, Microsoft's cloud tools (Intune, Azure Update Manager) or a third-party tool. WSUS still works but Microsoft has deprecated it, so don't build anything new on it.
- **Remote management:** **Windows Admin Center** (browser-based), PowerShell remoting and the built-in **OpenSSH Server** beat logging into every server with Remote Desktop.
- **Ansible manages Windows too**, over WinRM or SSH, with modules in the `ansible.windows` collection.
- **Backups:** back up at least two DCs' system state. Restoring AD is a skill to practice in a lab before you need it.

> **Try It Yourself (30 mins):** Microsoft offers free Windows Server evaluation images. In a lab VM, install Windows Server 2025, then run `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` and `Install-ADDSForest -DomainName lab.example.com`. After the reboot, create an OU and a user with PowerShell, link a GPO that sets a desktop wallpaper or screen lock, and join a second VM to the domain to watch it apply. Throw it all away when you're done.

### 37. Cloud Administration Basics: IAM, Instances, Cost and Tags

More and more of your "servers" will be rented: VMs in AWS, Azure or Google Cloud, managed databases, object storage. The sysadmin job doesn't disappear in the cloud; it moves up a layer. The console *is* the data center, and whoever controls the account controls everything.

#### IAM: The Real Root Password
**IAM (Identity and Access Management)** decides who can do what in a cloud account. A stolen cloud admin credential is far worse than a stolen server password: an attacker can delete every server, every backup and every snapshot in one script, or run up a huge bill mining cryptocurrency.
- **Lock away the root/owner account.** Strong unique password, hardware or app MFA, no access keys, used only for the few tasks that need it.
- **People log in through SSO** (Section 7) with MFA, and get **roles** with least privilege. Most people need read-only most of the time.
- **Programs use roles, not long-lived keys.** An instance or CI job should get temporary credentials from an attached role (AWS instance profiles, Azure managed identities, GCP service accounts with workload identity). Access keys in a config file eventually leak into Git.
- **Turn on the audit log** (AWS CloudTrail, Azure Activity Log, GCP Cloud Audit Logs) and keep it somewhere admins can't quietly delete.
- **Back up to a separate account** or with immutability, so one compromised credential can't destroy both production and its backups.

#### Instances
A cloud VM (an **instance**) starts from an **image**, gets a size (CPU and RAM), disks (block volumes), a network and a firewall (**security group** or network security group). Configure it at first boot with **cloud-init** user data instead of by hand:
```yaml
#cloud-config
users:
  - name: alex
    groups: sudo
    shell: /bin/bash
    sudo: "ALL=(ALL) NOPASSWD:ALL"      # Convenient for lab VMs; tighten for production
    ssh_authorized_keys:
      - ssh-ed25519 AAAAC3...FAKE-EXAMPLE-KEY alex@laptop
package_update: true
packages: [prometheus-node-exporter]
```
Then let Ansible take over (Section 33). Better still, describe the instances themselves in code with **Terraform** or **OpenTofu** (infrastructure as code), so the cloud side is as reproducible as the OS side. Use both layers of firewall: the security group at the edge, and `ufw`/`firewalld` on the host.

#### Cost Control
Cloud bills surprise people because everything is cheap per hour and nothing turns itself off.
- **Set budgets and billing alerts on day one** (every provider has them).
- **Hunt orphans:** unattached disks, old snapshots, idle load balancers, unused public IPs. They cost money while doing nothing.
- **Right-size** from real usage (Section 27), and **schedule** dev and test machines to stop at night.
- **Watch data egress:** moving data *out* of the cloud (or between regions) is billed, and it's the line item that surprises people most.

#### Tagging: Inventory for the Cloud
Tags are key-value labels on cloud resources, and they're how you answer "who owns this and can I delete it?" Agree on a small mandatory set and enforce it:

| Tag | Example | Why |
| :--- | :--- | :--- |
| `Owner` | `alex` | Who to ask before touching it |
| `Environment` | `prod` / `staging` / `dev` | What's safe to stop |
| `Service` | `shop` | Group costs and alerts by system |
| `CostCenter` | `ecommerce` | Who pays |
| `ExpiresOn` | `2027-01-31` | Temporary experiments clean themselves up |


> [!WARNING]
> **Never commit cloud credentials.** Bots scan public Git repositories for cloud keys within minutes of a push. If a key ever leaks, revoke it immediately in the console, then check the audit log for what it was used for. Deleting the commit is not enough.

> **Try It Yourself (20 mins):** In a free-tier or low-cost cloud account, set a billing alert first. Create an IAM user or role with read-only access, enable MFA, launch the smallest instance with the cloud-init snippet above, tag it with all five tags, connect with SSH, then terminate it and confirm its disk and public IP are gone too.

### 38. On-Call Life and Burnout Prevention

Owning servers usually means being reachable when they break. Done well, on-call is a manageable part of the job. Done badly, it's how good admins burn out and leave the field.

#### What Good On-Call Looks Like
- **A rotation, not a person.** One person on call forever is a single point of failure *and* a burnout plan. Even two people alternating weeks is a huge improvement. A primary and a secondary (backup) is ideal.
- **Clear expectations,** written down: response time (say, 15 minutes to acknowledge), what counts as a page, who to escalate to, and whether on-call time is compensated or gives time off in lieu.
- **Pages are rare and real.** If you're woken up more than a couple of times a week, the problem is the alerting (Section 14) or the system, not your stamina. Track pages per week as a number and treat a rising count as a bug.
- **Every page gets a runbook,** and every confusing page gets a runbook improvement afterward.
- **Handoffs:** at the end of a shift, a short note: what fired, what's still open, what to watch.
- **Tools:** a paging app (PagerDuty, Opsgenie-style services, Grafana OnCall, or ntfy for a tiny team), a charged phone, and the laptop with VPN set up *before* you need it.

#### Protecting Yourself
- **After a night page, start late.** Sleep debt makes the next incident worse.
- **Off call means off.** Mute work chat. The rotation exists so you can.
- **Reduce toil relentlessly.** Every manual fix that recurs is a candidate for automation (Rule 1). Google's SRE practice aims to keep repetitive manual work to well under half of an engineer's time; aim for that too.
- **Say "I don't know" early.** Escalating after 20 minutes of being stuck is professional. Struggling alone for three hours is not heroic.
- **Watch for the signs** of burnout: dreading the pager when it's silent, cynicism about users, trouble sleeping on off weeks. Raise it with your manager; a good one wants to know.

> [!TIP]
> **Measure your on-call week.** Keep a tiny log: pages, time to acknowledge, time to resolve, how many were actionable. After a month, the numbers make the case for fixing noisy alerts or adding a second person far better than "I'm tired" ever will.


### 39. Something Broke, Now What? The Troubleshooting Playbook

The Linux guide's Section 36 gives a general five-step loop: read the error, check the obvious, check the logs, check resources, then search. Here it is applied to the six problems you'll see most as an admin. For every one: **mitigate first, find the root cause second, write it down third.**

#### 1. Disk Full ("No space left on device")
```bash
df -h; df -i                                     # Space AND inodes (millions of tiny files fill inodes)
sudo du -xh / --max-depth=2 2>/dev/null | sort -h | tail -15
sudo journalctl --vacuum-size=500M               # Quick win if the journal is huge
sudo lsof +L1                                    # Deleted files still held open by a process
```
If `du` and `df` disagree, a process is holding a deleted file open: restart that service to release the space. Usual culprits: logs without rotation (Section 10), old backups or dumps, Docker images (`docker system df`), core dumps. Then grow the disk if needed (Section 12) and add a prediction alert (Section 27).

#### 2. Server Unreachable
Work from the outside in, one layer at a time:
```bash
ping -c 3 web1.example.com          # DNS resolves? Host answers? (some block ping, so not conclusive)
dig +short web1.example.com         # Is the name pointing where you think?
nc -vz web1.example.com 22          # Is the SSH port reachable?
ssh -v web1                         # Where exactly does the connection stall?
```
No answer at all: check the provider console (is the instance running? did it fail a status check?), then the security group, then use the **serial console** to see whether it's stuck at boot (a bad `fstab` is classic, Section 11). Port open but login fails: keys, `AllowGroups`, `fail2ban` (did it ban your IP?) or a full disk preventing login.

#### 3. Service Won't Start
```bash
systemctl status myapp --no-pager -l            # The last log lines and the exit code
journalctl -u myapp -b -n 50 --no-pager         # More context
sudo nginx -t                                   # Or the app's own config test
sudo ss -tulpn | grep :8080                     # "Address already in use"?
sudo -u myapp /opt/myapp/bin/server --port 8080 # Run it by hand as its own user to see the raw error
sudo ausearch -m AVC -ts recent                 # SELinux denial? (AppArmor: journalctl -k | grep -i apparmor)
```
Typical causes: a config typo, a taken port, permissions, a missing environment file, an SELinux label, or a dependency not ready. After editing a unit file, run `systemctl daemon-reload`.

#### 4. High Load / "Everything Is Slow"
Run the 60-second checklist from Section 15 and classify the bottleneck: CPU (`us`/`sy` high, run queue above `nproc`), memory (swap activity, OOM kills in `journalctl -k`), disk (`wa` high, `iostat` `%util` near 100) or network. Then find the process with `top`/`htop`, `pidstat` or `iotop`. Compare with Grafana: what changed when the graphs bent? A deploy, a cron job, a traffic spike, a backup running during business hours? Mitigate (restart the runaway process, pause the batch job, add capacity), then fix the cause.

#### 5. Time Drift
Symptoms: TLS errors saying certificates are "not yet valid," Kerberos or AD logins failing, logs out of order, TOTP codes rejected.
```bash
timedatectl                       # "System clock synchronized: no" is the smoking gun
chronyc tracking                  # How far off?
chronyc sources -v                # Can it reach any time source? (^? means unreachable)
sudo chronyc makestep             # Step the clock now instead of slowly slewing
```
Usual causes: blocked outbound NTP (UDP 123, or TCP 4460 for NTS), no sources, or a VM restored from a snapshot. Fix the sources (Section 16) and confirm `synchronized: yes`.

#### 6. Expired Certificate
```bash
echo | openssl s_client -connect shop.example.com:443 -servername shop.example.com 2>/dev/null | openssl x509 -noout -enddate
sudo certbot certificates
sudo certbot renew --dry-run      # Read the error: firewall? DNS? rate limit?
sudo certbot renew && sudo systemctl reload nginx
```
If the renewal file on disk is new but browsers still see the old one, the web server wasn't reloaded (add the deploy hook from Section 19). If renewal fails, the error usually names the cause: port 80 blocked (Section 34), DNS pointing elsewhere, or an expired DNS API token. Once fixed, make sure an expiry alert exists so it never surprises you again.

> [!CAUTION]
> **Same golden rule as the Linux guide: never run a command you can't explain**, especially as root on production at 3 AM. Advice from forums and AI assistants is often right and occasionally destructive. Read it, understand it, prefer the reversible option, and write down what you ran in the incident timeline.

---

## Appendix A: The "Pro Enough" SysAdmin Cheat Sheet

Grouped by job. The section number tells you where the full story lives. Where the families differ, Ubuntu comes first and RHEL/Rocky/Alma second.

### Users and Access
| Task | Command | Notes |
| :--- | :--- | :--- |
| Create a user | `sudo useradd -m -s /bin/bash -c "Name" alex` | Section 5 |
| Add to a group | `sudo usermod -aG group alex` | Never forget `-a` |
| Lock and expire | `sudo usermod -L -e 1 alex` | Blocks key logins too |
| Who has sudo? | `getent group sudo` / `getent group wheel` | Section 6 |
| Edit sudo rules | `sudo visudo -f /etc/sudoers.d/name` | `visudo -c` checks all |
| Audit SSH keys | `ssh-keygen -lf ~/.ssh/authorized_keys` | Fingerprints per key |

### Packages and Patching
| Task | Command | Notes |
| :--- | :--- | :--- |
| Pending updates | `apt list --upgradable` / `dnf check-update` | Section 8 |
| Security advisories | `dnf updateinfo list --security` | RHEL family |
| Auto-update dry run | `sudo unattended-upgrade --dry-run --debug` | Ubuntu |
| Reboot needed? | `cat /var/run/reboot-required` / `dnf needs-restarting -r` | |
| Hold a package | `sudo apt-mark hold pkg` | Write down why |

### Services, Timers and Logs
| Task | Command | Notes |
| :--- | :--- | :--- |
| Anything broken? | `systemctl --failed` | Section 9 |
| Override a unit | `sudo systemctl edit nginx` | `systemctl cat` shows the result |
| List timers | `systemctl list-timers` | |
| Errors this boot | `journalctl -b -p err` | Section 10 |
| Last boot's end | `journalctl -b -1 -e` | Why did it crash? |
| Test log rotation | `sudo logrotate --debug /etc/logrotate.d/app` | |

### Storage and Backups
| Task | Command | Notes |
| :--- | :--- | :--- |
| Disks and UUIDs | `lsblk -f` | Section 11 |
| Check fstab | `sudo findmnt --verify && sudo mount -a` | Before rebooting |
| Grow partition, LV, FS | `growpart /dev/vda 3; pvresize /dev/vda3; lvextend -r -l +100%FREE <lv>` | Section 12 |
| RAID status | `cat /proc/mdstat` | |
| Disk health | `sudo smartctl -H /dev/sda` | |
| Backup / list / check | `restic backup <paths>` / `restic snapshots` / `restic check` | Section 13 |
| Restore one file | `restic restore latest --target /tmp/r --include <path>` | Drill monthly |

### Monitoring and Performance
| Task | Command | Notes |
| :--- | :--- | :--- |
| Validate Prometheus | `promtool check config prometheus.yml` | Section 14 |
| 60-second triage | `uptime; vmstat 1 5; iostat -xz 1 3; free -h` | Full list in Section 15 |

### Network, Time and Security
| Task | Command | Notes |
| :--- | :--- | :--- |
| Apply netplan safely | `sudo netplan try` | Section 16 |
| Static IP (RHEL) | `nmcli con mod <con> ipv4.method manual ipv4.addresses ...` | |
| DNS status | `resolvectl status` | |
| Time sync | `timedatectl; chronyc tracking` | |
| Effective sshd config | `sudo sshd -t && sudo sshd -T` | Section 17 |
| Firewall | `sudo ufw status numbered` / `sudo firewall-cmd --list-all` | |
| Banned IPs | `sudo fail2ban-client status sshd` | |
| SELinux denials | `sudo ausearch -m AVC -ts recent` | Section 18 |
| Fix SELinux labels | `sudo restorecon -Rv <path>` | |
| Certificates | `sudo certbot certificates` / `certbot renew --dry-run` | Section 19 |
| Remote cert expiry | `curl -vI https://host 2>&1 >/dev/null` | Look for `expire date`; openssl version in Section 19 |

### Ansible
| Task | Command | Notes |
| :--- | :--- | :--- |
| Reachability | `ansible all -m ping` | Section 21 |
| Run a command everywhere | `ansible all -a "uptime"` | |
| Dry run with diff | `ansible-playbook site.yml --check --diff` | Always first |
| One host only | `ansible-playbook site.yml --limit web1` | |
| Encrypt secrets | `ansible-vault create vault.yml` | Section 22 |

### Windows and PowerShell
| Task | Command | Notes |
| :--- | :--- | :--- |
| Find commands | `Get-Command -Noun Service` | Section 36 |
| Service status | `Get-Service -Name Spooler` | `Restart-Service` to restart |
| Recent events | `Get-WinEvent -LogName System -MaxEvents 20` | |
| Disable a user | `Disable-ADAccount -Identity pat` | |
| Applied GPOs | `gpresult /r` | `gpupdate /force` re-applies |
| Port test | `Test-NetConnection host -Port 443` | |

---

## Appendix B: The "Pro Enough" Glossary

Every term, acronym and tool mentioned in this guide, in plain English.

### A
- **ACME (Automatic Certificate Management Environment):** The protocol Let's Encrypt and other CAs use to issue and renew certificates automatically.
- **Active Directory (AD DS, Active Directory Domain Services):** Microsoft's directory service for users, groups, computers and policy on Windows networks.
- **Ad-hoc command:** A one-off Ansible command run across hosts without a playbook.
- **Agentless:** Managed without installing a permanent agent on the target; Ansible uses plain SSH.
- **Alert fatigue:** When so many unimportant alerts fire that people start ignoring all of them.
- **Alertmanager:** The Prometheus component that groups, silences and routes alerts.
- **Ansible:** An agentless configuration management tool that applies YAML playbooks over SSH.
- **Ansible Galaxy:** The public hub for sharing Ansible roles and collections.
- **Ansible Vault:** Ansible's built-in tool for encrypting secrets in variable files.
- **AppArmor:** Path-based mandatory access control used by Ubuntu, Debian and SUSE.
- **Append-only:** A storage mode where new data can be added but existing data can't be changed or deleted.
- **ARI (ACME Renewal Information):** An ACME extension that lets a CA tell clients when to renew.
- **auditd:** The Linux audit daemon, which records security-relevant events.
- **Authentik / Keycloak:** Open-source identity providers for SSO.

### B
- **Backup:** An independent copy of data stored separately from the original, restorable if the original is lost.
- **Blackbox exporter:** A Prometheus exporter that probes endpoints from outside (HTTP, TCP, TLS expiry).
- **Blameless postmortem:** An incident review that looks for system weaknesses rather than someone to blame.
- **BOFH (Bastard Operator From Hell):** A long-running humor column about a villainous sysadmin; a symbol of the gatekeeper attitude to avoid.
- **BorgBackup:** A deduplicating, encrypted backup tool similar to restic.
- **Break-glass account:** An emergency admin account kept sealed for when normal access fails.
- **Btrfs:** A copy-on-write Linux filesystem with built-in snapshots and checksums.

### C
- **CAB (Change Advisory Board):** A group that reviews risky changes in larger organizations.
- **CA (Certificate Authority):** An organization that signs certificates to vouch for a server's identity.
- **Canary:** Rolling a change out to one low-risk machine first to catch problems early.
- **Capacity planning:** Forecasting resource needs so you add capacity before running out.
- **certbot:** The EFF's popular ACME client for getting and renewing Let's Encrypt certificates.
- **CFEngine / Puppet / Chef / Salt:** Configuration management tools; CFEngine came first, Puppet and Chef popularized the idea.
- **Change management:** The practice of planning, reviewing, communicating and recording changes.
- **chrony:** The time-sync daemon used by current Ubuntu and RHEL-family systems.
- **CIS Benchmarks (Center for Internet Security):** Free, detailed hardening checklists for operating systems and software.
- **Cloud-init:** The tool that configures cloud VMs at first boot from user data.
- **Collection (Ansible):** A packaged bundle of modules and roles, such as `ansible.posix` or `community.general`.
- **Configuration drift:** When servers slowly diverge from their intended configuration through manual changes.
- **Configuration management:** Describing system configuration as code and applying it automatically.
- **cron:** The classic Unix job scheduler.

### D
- **Dead man's switch (heartbeat):** A monitor that alerts when an expected "I ran" ping doesn't arrive.
- **Decision record:** A short document explaining why a technical choice was made.
- **Deduplication:** Storing identical chunks of data only once.
- **DevOps:** A culture and set of practices joining development and operations; also a job title.
- **dmesg:** The command that prints kernel messages.
- **dnf / dnf-automatic:** The RHEL-family package manager, and its automatic update service.
- **DNS-01 / HTTP-01 challenge:** ACME methods for proving domain control via a DNS record or a file served on port 80.
- **Docker:** The most popular tool for building and running containers.
- **Domain / Domain controller (DC):** In AD, a shared directory of users and computers, and the server that runs it.
- **Drop-in (override):** A small config file that adds to or overrides a main config without editing it.

### E
- **Egress:** Data leaving a network or cloud region, often billed by cloud providers.
- **Elastic stack / OpenSearch:** Search-based platforms often used for central logging.
- **Entra ID:** Microsoft's cloud identity service (formerly Azure AD).
- **EPEL (Extra Packages for Enterprise Linux):** A community repository of extra packages for the RHEL family.
- **Error budget:** In SRE, the amount of unreliability an SLO allows, used to balance speed against stability.
- **EULA (End User License Agreement):** The license terms you accept to use commercial software.
- **ext4:** The standard, mature Linux filesystem and Ubuntu's default.

### F
- **fail2ban:** A tool that bans IPs showing repeated failed logins.
- **firewalld:** The RHEL family's zone-based firewall manager.
- **Forest:** The top-level container of one or more AD domains.
- **FreeIPA:** An open-source identity server for Linux combining LDAP, Kerberos, DNS and a CA.
- **fstab:** `/etc/fstab`, the file listing filesystems to mount at boot.

### G
- **GLPI / Snipe-IT:** Open-source IT asset management tools.
- **GPO (Group Policy Object):** A bundle of Windows settings applied to users or computers in an OU.
- **Grafana:** A dashboard tool for metrics and logs.
- **Grafana Loki / Alloy:** A log aggregation system and its collection agent.
- **Group:** A named set of users that can be granted access together.

### H
- **Handler:** An Ansible task that runs only when notified by a change.
- **HashiCorp Vault / Smallstep / Teleport:** Tools that, among other things, issue short-lived SSH certificates.
- **Headroom:** Spare capacity kept to absorb spikes and failures.
- **Healthchecks.io:** A service that monitors scheduled jobs via heartbeat pings.

### I
- **IaC (Infrastructure as Code):** Defining infrastructure in version-controlled files (Terraform, OpenTofu).
- **IAM (Identity and Access Management):** The cloud system controlling who can do what.
- **Idempotent:** Producing the same result whether run once or many times.
- **IdP (Identity Provider):** The service that authenticates users for SSO.
- **Immutable backup:** A backup that can't be changed or deleted for a set period.
- **Incident commander:** The person who coordinates an incident response.
- **Instance:** A virtual machine in the cloud.
- **Intune / Azure Update Manager:** Microsoft cloud services for managing and patching Windows devices and servers.
- **Inventory:** In Ansible, the list of managed hosts; generally, the record of all assets.
- **iostat / mpstat / pidstat / sar:** Performance tools from the `sysstat` package.

### J
- **Jinja2:** The templating language Ansible uses.
- **journald / journalctl:** systemd's logging service and the tool to read it.

### K
- **Kerberos:** A ticket-based authentication protocol used by AD and FreeIPA.
- **kpatch / Livepatch:** Red Hat's and Canonical's kernel live patching services.
- **Kubernetes:** A system for running and scaling containers across many machines.

### L
- **LDAP (Lightweight Directory Access Protocol):** The standard protocol for querying directories of users and groups.
- **Least privilege:** Granting only the minimum access needed, for the minimum time.
- **Let's Encrypt:** A free, automated certificate authority.
- **Load average:** The average number of processes running or waiting, over 1, 5 and 15 minutes.
- **logrotate:** The tool that rotates, compresses and deletes old log files.
- **LTS (Long-Term Support):** A release supported with updates for several years.
- **LVM (Logical Volume Manager):** A layer that pools disks into flexible, resizable volumes.
- **Lynis:** A free security auditing tool for Unix-like systems.

### M
- **MAC (Mandatory Access Control):** System-wide policy limiting what programs may do, regardless of user (SELinux, AppArmor).
- **Maintenance window:** An agreed, announced time when disruptive work is allowed.
- **mdadm:** The Linux software RAID tool.
- **MFA (Multi-Factor Authentication):** Logging in with something you know plus something you have.
- **Microsoft Entra ID:** See Entra ID.
- **Multipass:** Canonical's tool for launching Ubuntu VMs with one command.

### N
- **NetBox:** An open-source infrastructure inventory and "source of truth."
- **netplan:** Ubuntu's YAML-based network configuration system.
- **NetworkManager / nmcli:** The RHEL family's network service and its command-line tool.
- **nftables:** The modern Linux kernel packet-filtering framework behind ufw and firewalld.
- **nginx:** A popular web server and reverse proxy.
- **nmap:** A network scanner for discovering hosts and open ports (use only on networks you're authorized to scan).
- **node_exporter:** The Prometheus exporter for Linux system metrics.
- **ntfy:** A simple open-source push-notification service, handy for alerts.
- **NTP / NTS (Network Time Protocol / Network Time Security):** The protocol for syncing clocks, and its authenticated extension.

### O
- **Object lock:** An object-storage feature that makes data immutable for a set period.
- **OIDC (OpenID Connect):** A modern SSO protocol built on OAuth 2.0.
- **Okta:** A commercial identity provider for SSO.
- **On-call:** Being the person responsible for responding to alerts during a shift.
- **OOM killer (Out Of Memory):** The kernel feature that kills processes when memory runs out.
- **OpenLDAP:** The classic open-source LDAP server.
- **OpenSCAP:** A tool that scans systems against security profiles such as CIS.
- **OU (Organizational Unit):** A container in AD for organizing objects and linking policy.

### P
- **Page:** An urgent alert that notifies a person immediately.
- **PagerDuty:** A commercial paging and on-call scheduling service.
- **Playbook:** An Ansible YAML file describing tasks to run on hosts.
- **PostgreSQL / pg_dump:** A popular open-source database, and its tool for making logical backups.
- **Postmortem:** A written review of an incident and its follow-up actions.
- **PowerShell:** Microsoft's object-based shell and scripting language.
- **Prometheus:** An open-source metrics system that scrapes, stores and alerts on time series.
- **Proxmox VE:** An open-source virtualization platform popular in homelabs and small businesses.
- **PSI (Pressure Stall Information):** Kernel metrics for time spent waiting on CPU, memory or I/O.

### Q
- **Quota:** A limit on how much disk space a user or group can use.

### R
- **RAID (Redundant Array of Independent Disks):** Combining disks for redundancy or speed; not a backup.
- **Read replica:** A read-only copy of a database that offloads reporting queries.
- **realmd:** A tool for joining Linux machines to AD or FreeIPA domains.
- **restic:** A fast, encrypted, deduplicating backup tool.
- **rest-server:** restic's HTTP backup repository server, with an append-only mode.
- **Role:** In Ansible, a reusable bundle of tasks and files; in the cloud, a set of permissions an identity can assume.
- **RPO / RTO (Recovery Point / Time Objective):** How much data you can afford to lose, and how long you can afford to be down.
- **RSAT (Remote Server Administration Tools):** Microsoft's admin tools, including PowerShell's ActiveDirectory module.
- **rsyslog:** The classic Linux logging daemon that writes text logs and forwards them.
- **Runbook:** A written, step-by-step procedure for a routine or emergency task.

### S
- **Samba / SMB:** Software and protocol for Windows-style file sharing, often run on Linux.
- **SAML (Security Assertion Markup Language):** An XML-based SSO protocol common in enterprises.
- **Security group:** A cloud provider's virtual firewall for instances.
- **SELinux (Security-Enhanced Linux):** Label-based mandatory access control, default on the RHEL family.
- **Service account:** A non-human account that runs a program.
- **SLO (Service Level Objective):** A target for reliability, such as 99.9% of requests succeeding.
- **SMART:** Disk self-monitoring data that predicts failures.
- **Snapshot:** A point-in-time view of a volume; fast, but not a substitute for backups.
- **SRE (Site Reliability Engineering):** Running operations as a software engineering discipline.
- **SSH certificates:** Short-lived signed SSH credentials issued by an internal CA.
- **SSO (Single Sign-On):** Logging in once to access many systems.
- **SSSD (System Security Services Daemon):** The Linux client that connects to directories and caches identities.
- **sudo / sudoers / sudo-rs:** Running commands as root, its rules file, and the Rust rewrite Ubuntu ships by default.
- **sysstat:** The package that provides `iostat`, `mpstat`, `pidstat` and `sar`.
- **systemd-resolved:** systemd's DNS resolver service.
- **systemd:** The Linux system and service manager.

### T
- **Tag:** A key-value label on a cloud resource.
- **Terraform / OpenTofu:** Infrastructure-as-code tools for creating cloud resources from files.
- **Timer:** A systemd unit that starts another unit on a schedule.
- **TLS (Transport Layer Security):** The encryption protocol behind HTTPS.
- **Toil:** Repetitive, manual operational work that automation could remove.

### U
- **UID (User ID):** The number Linux uses to identify a user.
- **ufw (Uncomplicated Firewall):** Ubuntu's simple firewall front end.
- **Unattended-upgrades:** Ubuntu and Debian's automatic update service.
- **Unit:** Anything systemd manages (service, timer, mount, socket).
- **Uptime Kuma:** A self-hosted tool for outside-in uptime and certificate checks.
- **USE method:** Checking Utilization, Saturation and Errors for every resource.
- **UUID (Universally Unique Identifier):** A stable ID for a filesystem, used in `fstab`.

### V
- **visudo:** The safe way to edit sudoers files, with a syntax check.
- **VMware:** A commercial virtualization platform that made running many VMs per server mainstream.
- **Volume group / logical volume:** LVM's pool of storage, and a resizable volume carved from it.

### W
- **WAL (Write-Ahead Log):** PostgreSQL's change log; archiving it allows point-in-time recovery.
- **Windows Admin Center:** Microsoft's browser-based server management tool.
- **WinRM (Windows Remote Management):** The protocol behind PowerShell remoting, also used by Ansible.
- **WSUS (Windows Server Update Services):** Microsoft's deprecated on-premises update server.

### X
- **XFS:** A high-performance filesystem, default on the RHEL family; it can grow but not shrink.

### Z
- **ZFS:** A combined volume manager and filesystem with checksums, snapshots and replication.

---

## Appendix C: Where to Learn More

### Books
- ***UNIX and Linux System Administration Handbook* (Nemeth, Snyder, Hein, Whaley, Mackin; Addison-Wesley):** The "purple book." Broad, opinionated and practical; the closest thing the field has to a textbook.
- ***The Practice of System and Network Administration* (Limoncelli, Hogan, Chalup):** The process side: change management, documentation, help desks, and running IT as a service.
- ***Site Reliability Engineering* and *The Site Reliability Workbook* (Google, O'Reilly):** Error budgets, toil, postmortems and on-call. Both are free to read at `sre.google`.
- ***Systems Performance* (Brendan Gregg, Addison-Wesley):** The deep dive behind Section 15, including the USE method.
- ***Ansible for DevOps* (Jeff Geerling):** The friendliest Ansible book, kept up to date by its author.
- ***The Phoenix Project* (Kim, Behr, Spafford, IT Revolution):** A novel about a struggling IT department; the most readable introduction to DevOps thinking.

### Official Docs Worth Bookmarking
- **Ubuntu Server documentation (`documentation.ubuntu.com/server`)** and **Red Hat's RHEL documentation (`docs.redhat.com`):** Clear how-tos for every topic in Part 2.
- **The Arch Wiki (`wiki.archlinux.org`):** Still the best explanation of systemd, LVM, filesystems and more, whatever distro you run.
- **Ansible documentation (`docs.ansible.com`)** and **Prometheus docs (`prometheus.io/docs`).**
- **Let's Encrypt docs (`letsencrypt.org/docs`):** Rate limits, challenge types and lifetime changes.
- **Microsoft Learn (`learn.microsoft.com`):** Free Windows Server, Active Directory and PowerShell training paths.

### Sites and Communities
- **Brendan Gregg's site (`brendangregg.com`):** Performance tools, the USE method and Linux observability diagrams.
- **r/sysadmin and r/homelab (Reddit):** Real-world war stories, vendor gripes and homelab inspiration.
- **ServerFault (`serverfault.com`):** The Stack Exchange Q&A site for system administrators.
- **USENIX SREcon talks (`usenix.org`):** Excellent free conference videos on reliability and operations.

### YouTube
- **Learn Linux TV (Jay LaCroix):** Structured Linux server, Ansible and Proxmox tutorials.
- **Jeff Geerling:** Ansible, homelabs and Raspberry Pi clusters.
- **Lawrence Systems:** Practical small-business networking, firewalls and self-hosting.
- **TechWorld with Nana:** Clear DevOps, Kubernetes and cloud explainers.
- **John Savill's Technical Training:** Deep, clear Azure and Microsoft infrastructure content.

### Hands-On Practice
- **Your own homelab:** A spare PC running Proxmox VE, or three VMs on your laptop, is the best teacher there is. Rebuild it from Ansible until it's boring.
- **KillerCoda (`killercoda.com`):** Free browser-based Linux and Kubernetes scenarios.
- **SadServers (`sadservers.com`):** Broken Linux servers you fix in your browser; troubleshooting practice in the spirit of Section 39.
- **Microsoft's free Windows Server evaluation** and **cloud free tiers:** Practice AD and IAM without touching production (set a billing alert first).

---

### One Final Rule of Being "Pro Enough"
You will make a change that breaks something. Every admin has, and the good ones remember it fondly because of what they learned. What makes you trustworthy isn't never breaking things; it's having a backup you've tested, a rollback you wrote down beforehand, monitoring that tells you first, and the honesty to say "that was me, here's the fix, and here's how we'll stop it happening again." Do that, and you're pro enough.

---

*© 2026 Sam Posten, ProEnough LLC. This guide is free to read, print, share, and adapt under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0): credit "Sam Posten, ProEnough LLC (proenough.com)" and share any adapted versions under the same license. Latest edition: [proenough.com/guides](https://proenough.com/guides/).*
