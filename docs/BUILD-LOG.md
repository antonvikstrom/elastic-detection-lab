# Build Log: Elastic Observability & Detection Lab
 
This is my full record of how I built the project, step by step, including the mistakes I made and how I fixed them. The short version is the [README](../README.md).
 
I built it between 1 and 3 December 2026.
 
**End result:** a single-node Elastic Stack 9.5.7 (Elasticsearch + Kibana) in Docker on its own VM, TLS everywhere, a Fleet Server that agents in other zones can reach through pfSense, and a Linux client onboarded with one Ansible command (second run `changed=0`), sending syslog, auth, auditd and file-integrity events. I then wrote three detection rules based on a real incident, tested each one, and built a dashboard.
 
## Overview
 
```
ansible-ctl (10.1.1.30, LAN)
   │  SSH 22, key only (admin + later Ansible)
   ▼
elastic-01 (10.1.1.40, LAN, VMID 116)
   ├─ Docker: es01 (Elasticsearch, 9200 HTTPS)
   ├─ Docker: kibana (5601 HTTPS)
   └─ Elastic Agent as Fleet Server (8220 HTTPS)
        ▲
        │  8220 + 9200 (pfSense OPT2 rule, alias ELASTIC_AGENT_PORTS)
        │
nix-client01 (10.1.3.101, OPT2)  ← Elastic Agent, enrolled by Ansible (step 2)
```
 
Files on elastic-01 (`~/elastic-stack/`):
 
```
elastic-stack/
├── docker-compose.yml   # setup → es01 → kibana
├── instances.yml        # which certificates to create, valid for 10.1.1.40
├── .env                 # version, memory limits, passwords (chmod 600, not in git)
└── ca.crt               # copy of my own CA, for curl tests
/etc/fleet-certs/        # ca.crt, fleet-server.crt, fleet-server.key (600)
```
 
---
 
## Part 0: Prep
 
### 0.1 Is there room on the host?
 
Elasticsearch wants about 4 GB of RAM. The M920q has 31 GiB, and with pfSense, nix-client01 and Kali running, 25 GiB was free. Splunk can stay off while I work in Elastic.
 
![p9-01-free-ram.png](images/p9-01-free-ram.png)
 
QCOW2 only works on file-based storage, so not `local-lvm`. `samsung-t7` had about 650 GiB free.
 
I picked Ubuntu Server 24.04.4, not 26.04, since Elastic Agent support for the newest release might lag.
 
### 0.2 Create the VM
 
Created in the web wizard: VMID 116, 4 cores (`host` CPU type), 8 GB RAM, 60 GB QCOW2 on `samsung-t7`, VirtIO SCSI single, bridge `vmbr1`, QEMU agent on.
 
The first time through, I'd missed **Discard**. Without it, the QCOW2 file on the T7 only grows and never shrinks when Elasticsearch deletes old data.
 
![p9-05-vm-confirm-no-discard.png](images/p9-05-vm-confirm-no-discard.png)
 
### 0.3 Install Ubuntu
 
- Static IP 10.1.1.40/24, gateway 10.1.1.1. The server vault has no DHCP.
- DNS **10.1.1.1 (pfSense)**, not dc01. dc01 is usually off, and elastic-01 doesn't need the AD domain.
 
Ubuntu only gives the root volume about half the disk by default. I expanded `ubuntu-lv` to the full ~58 GB, since Elasticsearch needs the space.
 
### 0.4 SSH key, then password login off
 
I decided to administer from ansible-ctl rather than jumpbox-01. jumpbox-01 runs Windows 10, which no longer gets updates without extended support, and has no `ssh-copy-id`. The trade-off: ansible-ctl now holds keys to more machines.
 
My first mistake was running `ssh-copy-id` as root on ansible-ctl. Root has no key, so it failed.
 
![p9-10-ssh-copy-id-no-identities.png](images/p9-10-ssh-copy-id-no-identities.png)
 
I switched to my own user with `su - tonies`, which already had an ed25519 key. Root should only be used for root tasks anyway.
 
Then I turned off password logins:
 
```bash
echo "PasswordAuthentication no" | sudo tee /etc/ssh/sshd_config.d/10-no-passwords.conf
sudo systemctl restart ssh
```
 
![p9-12-password-login-denied.png](images/p9-12-password-login-denied.png)
*I ran the test from elastic-01 to itself by mistake. The first "Permission denied" is because the private key lives on ansible-ctl. The second one is the real check: password login is refused.*
 
The Proxmox console still accepts the password, since it's a local login. That's my way back in if I ever break SSH.
 
### 0.5 Guest agent and snapshot
 
`systemctl enable qemu-guest-agent` printed a long warning. On Ubuntu it's a "static" unit that starts by itself when Proxmox's agent device exists, so the warning is harmless. I checked it with `qm agent 116 ping`.
 
Snapshot: `qm snapshot 116 clean-base`.
 
### 0.6 pfSense: let the Linux client reach Elastic
 
The target zone blocks the server vault by default. I made a port alias `ELASTIC_AGENT_PORTS` (8220 Fleet Server, 9200 Elasticsearch) and a pass rule on OPT2: `10.1.3.101 → 10.1.1.40`, placed **above** the `All_Private_IPs` block rule. Rules are checked top-down.
 
![p9-15-pfsense-opt2-rules.png](images/p9-15-pfsense-opt2-rules.png)
 
To test before anything was listening, I ran a temporary listener on elastic-01 (`nc -lk 8220`) and connected from nix-client01:
 
![p9-16-nc-8220-succeeded.png](images/p9-16-nc-8220-succeeded.png)
 
---
 
## Part 1: The Elastic Stack
 
### 1.1 Docker
 
Installed from Docker's own apt repo, not the snap. I use `sudo docker` instead of adding myself to the `docker` group, because that group is effectively root.
 
### 1.2 vm.max_map_count
 
Elasticsearch refuses to start if this is too low. Ubuntu 24.04 already sets 1048576 (`10-map-count.conf`); my file in `/etc/sysctl.d/` just makes it explicit.
 
### 1.3 Certificates
 
`instances.yml` lists the certificates to create: es01, kibana and fleet-server, all valid for `elastic-01`, `localhost`, 127.0.0.1 and **10.1.1.40**. The IP is what lets agents on other machines verify the certificate. I added Fleet Server up front so I wouldn't have to redo the certificates later.
 
### 1.4 .env and docker-compose.yml
 
`.env` holds the version (9.5.7), memory limits (ES 4 GB, so about 2 GB heap; Kibana 1.5 GB) and random passwords from `openssl rand -hex`. The passwords must be letters and numbers only, because the setup script can't handle special characters. The file is `chmod 600`, and its values are in my password manager.
 
`docker-compose.yml` is based on Elastic's official example, cut down to one node:
 
- **setup:** runs once. Creates my own CA and the certificates, then sets the `kibana_system` password.
- **es01:** security on, TLS on both HTTP and transport (one node, but configured the way a cluster would be).
- **kibana:** HTTPS, plus the three encryption keys. Without them, Elastic Security can't store detection rules and alerting properly.
 
When I pasted the long compose file into the Proxmox browser console, it got scrambled. Lines from the end showed up in the middle, and the heredoc never closed.
 
![p9-20-console-paste-mangled.png](images/p9-20-console-paste-mangled.png)
 
I cancelled with Ctrl+C and connected over SSH from my Mac's Terminal instead (Mac → ansible-ctl → elastic-01). Pasting works fine there. `sudo docker compose config --quiet` checked the file before starting.
 
### 1.5 Start and check
 
```bash
sudo docker compose up -d
sudo docker compose logs -f setup   # wait for "All done!"
sudo docker compose ps
```
 
My first curl test failed with `curl: (77) error setting certificate file`. There were two reasons:
 
![p9-22-curl-ca-error.png](images/p9-22-curl-ca-error.png)
 
1. I wasn't in `~/elastic-stack`, so `docker compose` found no compose file and never copied `ca.crt`.
2. `sudo docker compose cp` creates the file as root, so curl, running as me, couldn't read it.
 
I went into `~/elastic-stack`, copied the file again and ran `sudo chown $USER: ca.crt`.
 
![p9-23-curl-es-ok.png](images/p9-23-curl-es-ok.png)
*The certificate check passes against 10.1.1.40, which shows the IP in `instances.yml` works.*
 
### 1.6 Fleet: fix the default output
 
The default Fleet output pointed to `http://localhost:9200`. That's wrong for agents in two ways: `localhost` on nix-client01 means nix-client01 itself, and Elasticsearch only speaks HTTPS.
 
![p9-25-fleet-default-output-localhost.png](images/p9-25-fleet-default-output-localhost.png)
 
I changed the host to `https://10.1.1.40:9200` and pasted my CA into **Advanced YAML configuration**:
 
```yaml
ssl.certificate_authorities:
  - |
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
```
 
I generated that text on elastic-01 with:
 
```bash
{ echo "ssl.certificate_authorities:"; echo "  - |"; sed 's/^/    /' ca.crt; }
```
 
I didn't use the "CA trusted fingerprint" field. It only works when Elasticsearch sends the CA along with its own certificate, and my certutil setup sends only the server certificate.
 
![p9-27-output-advanced-yaml.png](images/p9-27-output-advanced-yaml.png)
 
### 1.7 Fleet Server
 
Fleet Server runs as an Elastic Agent directly on elastic-01, outside Docker, so I copied its certificates out of the Docker volume with `sudo docker compose cp` into `/etc/fleet-certs/`.
 
In Kibana: Add Fleet Server → **Advanced** (not Quick start, which uses its own self-signed certificates) → policy `fleet-server-policy` → **Production** mode → host `https://10.1.1.40:8220` → generate a service token.
 
Kibana's generated install command had two problems:
 
1. It downloaded `linux-arm64`. Kibana guessed from my browser, which runs on an Apple-chip Mac. elastic-01 needs `linux-x86_64`.
2. The service-token line was missing its `\`, so the command would stop there.
 
Final command (token left out):
 
```bash
sudo ./elastic-agent install --url=https://10.1.1.40:8220 \
  --fleet-server-es=https://10.1.1.40:9200 \
  --fleet-server-service-token=<TOKEN> \
  --fleet-server-policy=fleet-server-policy \
  --certificate-authorities=/etc/fleet-certs/ca.crt \
  --fleet-server-es-ca=/etc/fleet-certs/ca.crt \
  --fleet-server-cert=/etc/fleet-certs/fleet-server.crt \
  --fleet-server-cert-key=/etc/fleet-certs/fleet-server.key \
  --fleet-server-port=8220 \
  --install-servers
```
 
![p9-29-fleet-server-healthy.png](images/p9-29-fleet-server-healthy.png)
 
---
 
## Part 2: Onboarding with Ansible
 
### 2.1 Agent policy `linux-clients`
 
Created in Fleet → Agent policies, with "Collect system logs and metrics" on (that adds the **System** integration: syslog, auth.log, metrics). Then two more integrations.
 
**Auditd Manager** (`auditd-linux-clients`) records system calls in the kernel. Two rules, limited to real logged-in users (including `sudo`) so the agent's own activity doesn't flood the index:
 
```
-a always,exit -F arch=b64 -S execve -F auid>=1000 -F auid!=unset -k exec
-a always,exit -F arch=b64 -S chmod,fchmod,fchmodat -F auid>=1000 -F auid!=unset -k perm_mod
```
 
![p9-32-auditd-rules.png](images/p9-32-auditd-rules.png)
 
Gap to remember: `history -c` is a bash built-in and starts no process, so auditd can't see it. File integrity monitoring on `.bash_history` could cover that. I haven't built that rule yet.
 
**File Integrity Monitoring** (`fim-linux-clients`), not recursive, SHA-256 hashes, scan at start on. I kept Elastic's defaults `/usr/bin`, `/usr/sbin` and `/etc` (Velvet Ant also replaced `ssh`, `scp` and `ssh-keygen` in `/usr/bin`), but removed `/bin` and `/sbin`. On Ubuntu 24.04 they're only links to the `/usr` folders, so they'd give duplicate events. Added:
 
```
/etc/systemd/system
/etc/pam.d
/etc/ssh
/etc/cron.d
/var/spool/cron/crontabs
/usr/lib/x86_64-linux-gnu/security   # PAM modules (pam_unix.so)
/root
/root/.ssh
/home/nix-localadmin                 # .bash_history, without every browser cache file
/home/nix-localadmin/.ssh
```
 
`/var/log` is left out on purpose because it changes every second.
 
While I was typing, Kibana showed "Your integration policy has errors". It cleared by itself once the field lost focus.
 
### 2.2 Secrets and the CA
 
The enrollment token (Fleet → Enrollment tokens, row `linux-clients`) went into the existing Ansible Vault as `elastic_enrollment_token`. I used `EDITOR=nano ansible-vault edit ...` because I'd forgotten vim. `vault.yml.example` got the variable name with `CHANGE_ME`.
 
The CA certificate came over with `scp` from elastic-01. It's public, so it can live in the role's `files/`. The CA's private key never leaves the Docker volume.
 
### 2.3 The role
 
This time a role instead of one playbook, so it can be reused for more machines:
 
```
lab-ansible/
├── install_elastic_agent.yml       # hosts: linux_clients, become, role elastic_agent
└── roles/elastic_agent/
    ├── defaults/main.yml           # version 9.5.7, Fleet URL, CA path, temp folder
    ├── files/elastic-ca.crt
    └── tasks/main.yml
```
 
What the tasks do:
 
1. `stat` checks whether `/opt/Elastic/Agent/elastic-agent` exists.
2. Copies the CA to `/etc/elastic-agent-ca/ca.crt`.
3. A `block` that only runs if the agent is missing: download with **`get_url` and Elastic's published SHA-512 checksum**, unpack, then `elastic-agent install --non-interactive --url ... --enrollment-token ... --certificate-authorities ...` with `no_log: true` (keeps the token out of the output) and `creates:` as a second safety net.
4. `always:` removes the temporary folder, even if something fails.
5. Makes sure the `elastic-agent` service runs and starts at boot.
 
Because the `when` sits on the block, the `always` part is skipped too when the agent already exists. That's what makes the second run report `changed=0`.
 
ansible-lint complained that it wants a variable only at the **end** of a task name (`name[template]`). I fixed it with `sed -i 's/old/new/'`. After that it passed at the **production** profile.
 
![p9-38-lint-name-template.png](images/p9-38-lint-name-template.png)
 
### Bug: "No space left on device"
 
The first run downloaded and verified the package, then failed while unpacking.
 
![p9-40-unpack-no-space.png](images/p9-40-unpack-no-space.png)
 
`ansible linux_clients -a "df -h / /tmp" --ask-vault-pass` showed the cause: **`/tmp` on nix-client01 is a tmpfs**, a small filesystem in RAM. It's only 822 MB because the VM has 2 GB of memory, and the unpacked agent is over 1 GB. The disk itself had 14 GB free. (Ad-hoc `ansible` commands against `linux_clients` also need `--ask-vault-pass`, because the group's vault is always loaded.)
 
![p9-42-tmp-is-tmpfs.png](images/p9-42-tmp-is-tmpfs.png)
 
I changed the role to unpack into `/var/tmp`, which is on the disk. That's one line in `defaults/main.yml`, changed with `sed -i 's|/tmp/...|/var/tmp/...|'` (`|` as the separator because the text contains slashes). The `always` cleanup had already removed the half-unpacked files.
 
### 2.4 Success, then the idempotence proof
 
![p9-44-idempotent-run.png](images/p9-44-idempotent-run.png)
*Third run: `changed=0`, `skipped=5`. The whole install block is skipped.*
 
![p9-45-fleet-two-healthy.png](images/p9-45-fleet-two-healthy.png)
![p9-46-discover-nix-client01.png](images/p9-46-discover-nix-client01.png)
*Data arriving within a minute: `system.syslog` (filebeat) and auditd events (auditbeat) from nix-client01.*
 
## Part 3: Detections from a real incident
 
I based the detections on techniques from Unit 42's CL-UNK-1211 report and emulated them harmlessly on nix-client01.
 
### 3.1 What do Elastic's prebuilt rules cover with my data?
 
Add Elastic rules → tag `Data Source: Auditd Manager`. I pressed **Install all** by mistake (2,261 rules), which turned out to be harmless: installed prebuilt rules start out **disabled**. Only two were on by default, Endpoint Security (Elastic Defend) and Container Workload Protection. Both only forward alerts from products I don't run (`0/1` integrations, status Warning), so I disabled them.
 
The badge next to each rule (`1/1`, `1/4`, `2/7`) shows how many of the rule's integrations are installed. From the auditd-tagged list, I enabled the eight that match my emulation plan:
 
| Prebuilt rule | My technique | Rule status |
|---|---|---|
| Suspicious SUID Binary Execution (Auditd Sequence) | T1548.001 SUID bash | Runs |
| Authentication via Unusual PAM Grantor | Velvet Ant-style PAM | Runs |
| User or Group Creation/Modification | Test account for sshpass | Runs |
| Linux User Added to Privileged Group | Same | Runs |
| Potential Linux Backdoor User Account Creation | Same family (UID 0) | Runs |
| Tampering of Shell Command-Line History | T1070.003 | **Failed** |
| Attempt to Clear Logs via Journalctl | T1070.002 | **Failed** |
| Potential Data Exfiltration Through Curl | Exfiltration | **Failed** |
 
"Runs" means the rule runs without errors. It doesn't mean I tested it against that technique.
 
![p9-50-eight-rules-enabled-three-failed.png](images/p9-50-eight-rules-enabled-three-failed.png)
 
Three of them failed. They're ES|QL rules that ask for `process.command_line`. Elastic Defend fills that field; Auditd Manager doesn't. ES|QL stops with an error on an unknown column instead of just matching nothing. I disabled them.
 
![p9-54-rule-failure-command-line.png](images/p9-54-rule-failure-command-line.png)
 
What surprised me more was what was missing. Every rule for **systemd service creation, cron jobs and SSH `authorized_keys`** shows `0/1`. Their only data source is Elastic Defend.
 
![p9-51-systemd-rules-defend-only.png](images/p9-51-systemd-rules-defend-only.png)
 
So my main finding is that Elastic's prebuilt Linux rules are largely written for Elastic Defend's fields. With auditd as the source, some work, some fail on missing fields, and three of my six techniques (systemd, cron, SSH keys) aren't covered at all. That's where my own Sigma rules come in.
 
### 3.2 What the auditd data actually looks like
 
I ran `ls -la /tmp` on nix-client01 and opened the event (`event.action: executed`):
 
- **`process.title`** has the full command line as text (`ls --color=auto -la /tmp`). That's the replacement for `process.command_line`.
- **`process.args`** has the same as a list. Good for matching single arguments.
- **`tags: exec`** is the key from my auditd rule.
- **Surprise:** `process.executable` is **`/usr/lib/cargo/bin/coreutils/ls`**. nix-client01 runs **Ubuntu 26.04**, which ships the Rust rewrite of coreutils (uutils), just as it uses sudo-rs. A rule matching `/usr/bin/chmod` would miss everything here. **Match on `process.name`, not full paths.**
 
![p9-55-auditd-process-fields-rust-coreutils.png](images/p9-55-auditd-process-fields-rust-coreutils.png)
 
### 3.3 Sigma setup (on the Mac)
 
The rules live in my `detection-as-code` repo. New `.venv` with `requirements.txt` + `sigma-cli` + `pysigma-backend-elasticsearch`. pip picked sigma-cli 3.1.0 and pySigma 1.5.1 to match the backend. Targets `lucene`, `eql` and `esql` available.
 
I noticed the repo had **no `.gitignore`**, so the next `git add .` would have pushed the whole `.venv`. Added one (`.venv/`, `__pycache__/`, `.DS_Store`).
 
### 3.4 Rule 1: SUID or SGID bit set via chmod (T1548.001)
 
`rules/sigma/linux-suid-bit-set-chmod.yml`. Same layout as my DNS rules. Logsource `product: linux, service: auditd`, ECS field names directly (`process.name`, `process.args`), converted with `--without-pipeline`.
 
There's a trade-off here. Sigma normally uses generic fields (`Image`, `CommandLine`) plus a mapping pipeline. There's no ready-made pipeline from Linux auditd to ECS, so this rule converts cleanly to Elastic but would need a field mapping to run in Splunk.
 
My first version had a bug. `condition: selection_proc and 1 of selection_symbolic, selection_numeric` → `Expected end of text, found ','`. `1 of` only takes a pattern like `1 of selection_*`, not a list. Fixed to `selection_proc and (selection_symbolic or selection_numeric)`. On macOS, `sed -i` needs an argument: `sed -i '' 's/…/…/'`.
 
The two conversions:
 
```
# esql
from * metadata _id, _index, _version | where process.name=="chmod" and (process.args like "*+s*" or process.args in ("4755", "4750", "4777", "6755", "2755"))
 
# lucene
process.name:chmod AND (process.args:*\+s* OR (process.args:(4755 OR 4750 OR 4777 OR 6755 OR 2755)))
```
 
**I chose Lucene.** `process.args` holds several values, and in ES|QL `like` and `in` on a multi-value field return null with a warning, so that version would look right and never fire. Lucene matches if any value fits. The ES|QL version also searched `from *` (every index). **Lesson: a converted query can be syntactically valid but semantically wrong.**
 
Created as a **Custom query** rule: index `logs-auditd_manager.auditd-*`, language Lucene, severity High, risk 73, MITRE T1548.001, tags `Project 9` and `Sigma`, every 5 minutes.
 
![p9-57-rule-index-and-lucene-query.png](images/p9-57-rule-index-and-lucene-query.png)
 
### 3.5 Test: it fires
 
```bash
cp /bin/bash /tmp/.x
sudo chmod u+s /tmp/.x      # -rwsr-xr-x
```
 
Note: copied without `sudo`, so the file is owned by `nix-localadmin` and runs with *my* privileges, not root's. That doesn't matter for the detection, which only looks at the `chmod`. Cleaned up with `rm /tmp/.x`.
 
![p9-61-discover-chmod-match.png](images/p9-61-discover-chmod-match.png)
*The event at 10:18:35: `process.args [chmod, u+s, /tmp/.x]`.*
 
![p9-62-first-alert-suid.png](images/p9-62-first-alert-suid.png)
*Alert at 10:23:07 (next rule run), severity high, risk 73, host nix-client01. First full row: technique → evidence → rule → alert.*
 
### 3.6 Rule 2: new systemd service or timer (T1543.002, T1053.006)
 
This time I started from the data: emulate first, look at the event, then write the rule from real field names.
 
Emulation on nix-client01: a unit file with the attacker's name, `/etc/systemd/system/sys-update.service`, but a harmless `ExecStart` that appends `p9 test <date>` to `/tmp/p9-sys-update.log`. Then `daemon-reload` and `enable --now`, the same steps as the real persistence.
 
FIM recorded one event, a second *before* the service ran (write the file, then start it): `event.action: created`, `event.type: creation`, `file.extension: service`, `file.hash.sha256` filled in.
 
![p9-64-fim-event-systemd-created.png](images/p9-64-fim-event-systemd-created.png)
 
**No `process.*` or `user.*` fields.** FIM is using fsnotify, which only sees *that* a file changed, not *who* changed it. The "who" is in auditd (`process.title` of the `sudo tee` command). **FIM tells you what changed, auditd tells you who.** Joining them would be an EQL sequence rule (stretch goal).
 
`rules/sigma/linux-systemd-unit-created.yml`: `event.dataset: fim.event`, `event.action` created **or updated** (attackers also modify existing units, as in the BrainyCP incident), `file.path|startswith: /etc/systemd/system/`, `file.extension` **service or timer** (timers are systemd's cron, T1053.006). Medium/47.
 
Lucene:
 
```
event.dataset:fim.event AND (event.action:(created OR updated)) AND file.path:\/etc\/systemd\/system\/* AND (file.extension:(service OR timer))
```
 
The first time, I pasted the `sigma convert` *command* into Kibana's query field instead of its output.
 
![p9-66-mistake-command-in-query.png](images/p9-66-mistake-command-in-query.png)
 
The first emulation happened before the rule existed, so I removed the service (`disable --now`, `rm`, `daemon-reload`) and created it again. The removal makes a FIM `deleted` event, which the rule ignores.
 
![p9-70-alert-systemd-service.png](images/p9-70-alert-systemd-service.png)
*Alert at 13:49:10, medium, risk 47, reason "file event with file sys-update.service". Second row of the table done.*
 
### 3.7 Rule 3: SSH authorized_keys created or modified (T1098.004)
 
Setup: a lab-only test account `svc-backup` on nix-client01, a temporary pfSense rule on OPT3 (Kali → nix-client01, TCP 22, marked TEMP), and the two new paths `/home/svc-backup` and `/home/svc-backup/.ssh` added to the FIM integration. FIM can't use wildcards, so every user's `.ssh` folder must be listed by hand (in production that list would come from automation).
 
Emulation from Kali: a password login to the test account, a test public key appended to `authorized_keys`, then a key-only login. sshpass (used in the Unit 42 report) couldn't be installed because Kali's package mirror hung, so the password login was done by hand. Same log evidence.
 
What each data source saw:
 
- **system.auth (sshd):** the logins for `svc-backup` (22 events including PAM/session lines).
- **FIM:** `authorized_keys` changed, at 14:00:56 (baseline after the path was added) and 16:31:43 (the key being planted).
 
![p9-71-fim-authorized-keys-events.png](images/p9-71-fim-authorized-keys-events.png)
 
`rules/sigma/linux-ssh-authorized-keys-modified.yml`: `event.dataset: fim.event`, `event.action` created or updated, `file.path|endswith` `/.ssh/authorized_keys` or `/.ssh/authorized_keys2`. Medium/47, MITRE T1098.004, references Unit 42 and Velvet Ant.
 
The planting happened before the rule existed, so I made one more harmless change to the file. The alert came after the rule's first scheduled run (at most 5 minutes; I checked too early the first time).
 
![p9-73-three-alerts.png](images/p9-73-three-alerts.png)
*Three alerts on nix-client01: SUID chmod (high), systemd unit (medium), authorized_keys (medium). All three are techniques that Elastic's prebuilt rules didn't cover with auditd/FIM data.*
 
When the test was done, I removed the `svc-backup` account and its test key, the TEMP pfSense rule and the two extra FIM paths.
 
## Part 4: Dashboard and README
 
I built one Kibana dashboard, **Project 9 - Linux detection overview**, with four panels made in Lens: events per host, SSH logins by outcome, alerts by rule (from the **Security solution alerts** data view) and a table of file integrity changes by path. Then I wrote the README.
 
![p9-80-dashboard.png](images/p9-80-dashboard.png)
 
---
 
## Concepts I want to remember
 
- **Elastic's pieces vs Splunk's:** Elastic Agent ≈ Universal Forwarder, Fleet Server ≈ deployment server, Elasticsearch ≈ indexer, Kibana ≈ search head and UI.
- **Two separate trust paths:** agent → Fleet Server on 8220 (control: policies, check-ins) and agent → Elasticsearch on 9200 (data). Both need the CA, and the firewall must allow both.
- **Certificates must match the address you connect to.** That's why 10.1.1.40 is in `instances.yml`.
- **Docker volumes aren't normal folders.** Use `docker compose cp` to get files out, and remember the copy is owned by root.
- **pfSense applies rules on the interface where traffic enters,** top-down, first match wins.
- **`/tmp` can be RAM.** Newer Ubuntu setups may mount `/tmp` as tmpfs. Large unpacks belong in `/var/tmp`.
- **`when` on a block also applies to its `always` part.** That's what keeps the cleanup from reporting `changed` on an idempotent run.
- **Prebuilt rules assume their own data source.** Many of Elastic's Linux rules need Elastic Defend fields like `process.command_line`. With auditd: some work, some fail, some don't apply.
- **ES|QL and multi-value fields:** `like`/`in` on an array field return null. Lucene/KQL match any element.
- **Ubuntu 26.04 uses Rust coreutils** at `/usr/lib/cargo/bin/coreutils/`. Detect on `process.name`, not the full path.
- **Verify downloads.** `get_url` with `checksum: sha512:<url>` checks against the vendor's published hash.
 