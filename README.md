# Elastic Observability & Detection Lab

I've done most of my detection work in Splunk. When I saw a role that asked for Elastic, I wanted to find out how much of that work would carry over. So I set up Elastic in my home lab, onboarded a Linux client with Ansible, and tested the detections against techniques from a real Linux campaign published in October 2026.

The most useful thing I learned wasn't about Elastic itself. Elastic's prebuilt Linux rules mostly assume you run Elastic Defend, their EDR. I collect auditd and file integrity data instead, and with that data several of the techniques I tested had no working rule at all. I wrote my own Sigma rules to cover them.

![p9-80-dashboard.png](docs/images/p9-80-dashboard.png)

## The Setup

Everything runs on a Lenovo ThinkCentre M920q with Proxmox. pfSense splits the lab into zones.

```
ansible-ctl (10.1.1.30)  -- SSH, key only -->  elastic-01 (10.1.1.40)
        |                                        Elasticsearch :9200 (TLS)
        | Ansible role                           Kibana        :5601 (TLS)
        v                                        Fleet Server  :8220 (TLS)
nix-client01 (10.1.3.101, target zone)                ^
  Elastic Agent: System, Auditd Manager, FIM  --------+  pfSense allows only 8220 and 9200
```

I ran Elasticsearch and Kibana as a single node in Docker Compose, based on Elastic's official example. I made my own CA so that every connection uses TLS, including Kibana. Fleet Server runs as an Elastic Agent directly on the VM.

## Onboarding With Ansible

I wrote a small Ansible role that installs Elastic Agent and enrolls it in Fleet:

```bash
ansible-playbook install_elastic_agent.yml --ask-vault-pass
```

The role checks whether the agent is already there first. If it is, it skips the whole install, so the second run reports `changed=0`. The download is checked against Elastic's published SHA-512, and the enrollment token lives in Ansible Vault. I used `no_log` on the install step so the token never shows up in the output. The role passes `ansible-lint` at the production profile.

My first run failed with "No space left on device". That confused me, because the disk had 14 GB free. It turned out that `/tmp` on the client is a tmpfs, a small filesystem in RAM, only 822 MB. The unpacked agent is over 1 GB. I moved the unpacking to `/var/tmp`, which is on disk, and the second attempt worked. The cleanup step had already removed the half-unpacked files.

## Detections

I based the detections on Unit 42's report on a campaign they call CL-UNK-1211. It targeted government organisations, ran on Linux, and the report lists the techniques in detail. I picked a few that my logs should be able to see and emulated each one with harmless test actions in the lab.

### What Elastic's Prebuilt Rules Covered

I turned on the prebuilt rules that list Auditd Manager as a data source and matched my techniques. Five of them ran fine. Three failed straight away with:

```
Unknown column [process.command_line], did you mean [process.executable]?
```

`process.command_line` is filled in by Elastic Defend, not by auditd. For the persistence techniques (systemd services, cron jobs, SSH keys), every prebuilt rule I found had Elastic Defend as its only data source. So with my data, those techniques had no coverage.

### The Rules I Wrote

| Technique | Data source | Rule | Result |
|---|---|---|---|
| T1548.001 Setuid and Setgid | Auditd Manager | SUID or SGID bit set via chmod | Alert fired |
| T1543.002 Systemd Service | File Integrity Monitoring | New systemd service or timer | Alert fired |
| T1098.004 SSH Authorized Keys | File Integrity Monitoring | authorized_keys created or modified | Alert fired |

The Sigma files are in my [detection-as-code](https://github.com/antonvikstrom/detection-as-code) repo, next to my Splunk rules. I converted them with pySigma.

### Why I Used Lucene and Not ES|QL

pySigma can convert to both. The ES|QL version looked fine, but it would never have fired. `process.args` holds several values, and in ES|QL `like` and `in` return null on multi-value fields instead of matching. Lucene matches if any value fits, so I used Lucene in the rules.

Here is the same detection in three languages. The SPL version is for comparison only, I haven't run it in my Splunk:

```
# Lucene (what runs in Kibana)
process.name:chmod AND (process.args:*\+s* OR process.args:(4755 OR 4750 OR 4777 OR 6755 OR 2755))

# ES|QL (expand the list first)
FROM logs-auditd_manager.auditd-*
| WHERE process.name == "chmod"
| MV_EXPAND process.args
| WHERE process.args LIKE "*+s*" OR process.args IN ("4755","4750","4777","6755","2755")

# Splunk SPL (assumes linux:audit EXECVE events)
index=linux sourcetype=linux:audit type=EXECVE a0=chmod (a1="*+s*" OR a1 IN (4755, 4750, 4777, 6755, 2755))
```

## Things That Surprised Me

- My client runs Ubuntu 26.04, which ships the Rust version of coreutils. `chmod` lives at `/usr/lib/cargo/bin/coreutils/chmod`, not `/usr/bin/chmod`. A rule that matched on the full path would have missed everything, so my rules match on `process.name`.
- File integrity monitoring tells you that a file changed, but not who changed it. The "who" is in the auditd events. Linking the two would need a sequence rule.
- Fleet's default output pointed to `http://localhost:9200`. That works inside Docker, but every remote agent would have tried to send its data to itself. I changed it to the VM's address over HTTPS and gave the agents my CA.
- Pasting long files into the Proxmox browser console scrambled them. I switched to SSH from my Mac's terminal.

## Limitations

This is one Linux client in a home lab, so I haven't tuned anything for false positives at scale. The Sigma rules use Elastic's field names directly, so they would need a field mapping before they could run in Splunk. File integrity monitoring can't use wildcards either, so every user's `.ssh` folder has to be listed by hand. In a real environment I'd generate that list with Ansible.

## What I'd Do Next

- An EQL sequence rule that links a file change to the process that made it.
- Add Elastic conversion to the CI in my detection-as-code repo, so every Sigma rule is tested for both Splunk and Elastic.
- Onboard a Windows client with Sysmon.
- A rule for changes to PAM modules, which ties to the Velvet Ant report from June 2026.

## Repo Layout

```
docker/            docker-compose.yml, instances.yml, .env.example
ansible/           install_elastic_agent.yml, roles/elastic_agent/
docs/BUILD-LOG.md  the full build log, with every error and fix
docs/images/
```

## References

- Unit 42, CL-UNK-1211 (October 2026): https://unit42.paloaltonetworks.com/ai-campaign-targets-linux-infrastructure/
- Sygnia, Velvet Ant (June 2026): https://thehackernews.com/2026/06/china-linked-hackers-backdoored-linux.html
