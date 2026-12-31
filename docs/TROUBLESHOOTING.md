# Lessons Learned — Troubleshooting Log

Real problems I hit building Project Bastion, and how I worked through them. Each one
follows the same pattern: symptom, what I checked in order, the root cause, the fix,
and the lesson. (Addresses, hostnames, and credentials are omitted.)

---

## 1. A new cluster node silently refused to join

**Symptom:** I added a second node to my k3s cluster, but the cluster kept showing
only one node.

**What I checked (in order):**
- Did the join service exist on the new node? → It didn't.
- Were there any logs from it? → Empty.
- Could the new node reach the control-plane's API? → Yes, it answered.

**Root cause:** The install had returned as if it succeeded but had actually done
nothing. There was a one-character typo in the install URL, so the command downloaded
nothing and piped nothing into the shell.

**Fix:** Corrected the URL and re-ran the install while watching the output. The node
joined and both nodes came up healthy.

**Lesson:** A command returning quietly is not proof it worked. I now run installers
without the silent flag so a bad fetch errors loudly, and I verify the artifact
(the service) actually exists right after.

---

## 2. The IDS was running but the SIEM showed no alerts

**Symptom:** My intrusion-detection section in the SIEM was empty even though the IDS
service was enabled.

**What I checked (in order):**
- Was it detecting anything at all? → Its own alert view was empty.
- Did it have rules to match on? → No ruleset was loaded.
- After loading rules, the standard online test to trip it turned out to be a dead,
  parked domain, so it couldn't generate a detection.
- I wrote my own small rule and generated matching traffic → it alerted locally, but
  still nothing reached the SIEM.
- I checked the log-forwarding target → it wasn't set to include the IDS source.

**Root cause:** Three separate gaps stacked on top of each other — no rules, a dead
test, and a forwarding target that excluded the source.

**Fix:** Loaded a real ruleset, added a local test rule, and set the forwarding target
to include the IDS. A test ping then showed up as an alert in the SIEM.

**Lesson:** "Enabled" is not "working." I prove each link in the chain —
detect → forward → index — instead of assuming the first green light means the whole
path works.

---

## 3. Cloned VMs would have collided on the network

**Symptom:** I built two nodes by cloning a base VM. Left as-is, they would have
fought on the network.

**What I checked:** The clones shared the base VM's machine-id, and their network
config had a rule that bound only to the original VM's network-card address.

**Root cause:** Two clone-identity problems. A duplicate machine-id breaks anything
keyed to a unique host (like address leases and cluster node identity). And the
network config's hardware-address match pointed at the original card, so on a clone
with a new card address it never applied — the interface came up unconfigured.

**Fix:** Regenerated a fresh machine-id on each clone, and rewrote the network config
to key off the interface name instead of the old hardware address.

**Lesson:** Cloning copies identity, not just disk. Before trusting a clone, I reset
its unique fingerprints and check any config that's pinned to the original hardware.

---

## 4. Backups to a network share kept failing with a login error

**Symptom:** Scheduled VM backups to an SMB share failed to connect, reporting a login
error, even though the credentials were correct.

**What I checked (in order):**
- Were the credentials valid? → A manual SMB client connected fine, so credentials
  were good.
- Was the share set up right? → Fixed a folder that wasn't shared and a wedged
  account, but the backup tool still failed.
- Manual connect worked while the tool's own storage check failed → pointed at the
  tool's connector, not the server or credentials.

**Root cause:** The backup tool's built-in CIFS storage connector choked on this
particular SMB server.

**Fix:** Mounted the share at the OS level and registered that mount as directory
storage, bypassing the buggy connector. The target came up active and VMs backed up.

**Lesson:** When a manual test succeeds but the tool fails, the fault is the tool's
integration, not the service. Dropping to the OS layer is a reliable way around a
buggy plugin.

**Honest follow-up:** I have not yet tested a restore from these backups — that's my
next step. A backup you haven't restored is a guess.

---

## 5. I couldn't SSH into my own VMs

**Symptom:** SSH into a VM failed — one case refused the connection, another hung.

**What I checked (in order):**
- The target address → I had the wrong one.
- The firewall → a pass rule for that path was missing.
- On the Windows host → the SSH server wasn't installed, and once it was, its firewall
  rule was scoped to the wrong network profile.

**Root cause:** A mix: wrong address, a missing firewall rule, and a Windows firewall
rule that only applied to a private profile.

**Fix:** Corrected the address, added the firewall rule, installed the SSH server on
Windows, and set its firewall rule to apply to all profiles.

**Lesson:** "Can't connect" is rarely one thing. I work it in layers — address, then
path/firewall, then the service on the host — instead of guessing.

---

## 6. The host was off and I couldn't boot it remotely

**Symptom:** My lab host had powered off while I was away, with no way to turn it back
on remotely.

**What I checked:** Whether the board could auto-power-on after a power loss → that
setting isn't exposed on this hardware. Whether the network card could wake the
machine → it can, because it keeps standby power when the host is soft-off.

**Root cause:** No remote-boot capability existed yet, and the usual
restore-after-power-loss setting wasn't available.

**Fix:** Enabled Wake-on-LAN on the network card and made it survive reboots with a
small startup service, then tested it by sending a wake packet from another machine —
the host powered on.

**Lesson:** When one capability gap stops me and could stop me again, I build the
capability and test it, rather than patching the single incident. Also: I confirm a
hardware feature exists before planning around it.

---

## 7. Some pods failed to pull their image — and the right move was to wait

**Symptom:** After scaling a test deployment, some pods on one node showed an
image-pull error while the rest ran fine.

**What I checked:** That node's networking — it could reach the internet and resolve
the image registry by name.

**Root cause:** Networking was healthy, so the failure was transient: the registry
was briefly rate-limiting the pull.

**Fix:** Nothing manual. Kubernetes retried on its own and the pods came up Running.

**Lesson:** Not every red status needs intervention. When the platform is designed to
self-heal and the dependencies check out, the right call is to confirm it's transient
and let the retry happen — not to start changing things.
