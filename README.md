# Creating RSA Keys for Secure VPS Access: A No-Fluff Guide That Actually Works

So you've got a server — or you're about to get one — and someone told you to "use SSH keys instead of passwords." Good advice. But then you Googled "creating RSA keys" and ended up with seventeen tabs open, half of them contradicting each other, and one from 2011 that still references Windows XP.

Let's fix that.

This guide walks you through creating RSA keys from scratch, deploying them to your server, and locking things down properly. We'll also talk about where to actually *run* these keys — because a great key pair on a slow, unreliable server is like a high-security lock on a cardboard door.

---

## Why RSA Keys? The Short Version

Passwords are guessable, bruteforceable, and phishable. RSA keys are not. An RSA key pair consists of two mathematically linked pieces:

- **Private key** — lives only on your local machine. Never share it. Never copy it to a server.
- **Public key** — gets placed on your server. It can only be *used* by whoever holds the matching private key.

When you SSH into a server, your client proves it has the private key without ever transmitting it. Even if someone intercepts the connection, they get nothing useful. It's asymmetric cryptography doing its job.

The practical upshot: you stop worrying about password leaks, you can automate deployments without storing credentials in environment files, and you eliminate an entire class of brute-force attacks overnight.

---

## RSA vs. Ed25519: Which Should You Use?

Before we generate anything, a quick detour that'll save you from redoing this later.

**RSA** (specifically RSA 4096) is battle-tested and supported everywhere — every SSH client, every server, every CI/CD pipeline you'll ever touch. If "compatibility" is your top priority, RSA is your answer.

**Ed25519** is the modern alternative. It generates smaller keys, runs faster, and has cleaner security properties. For new setups where you control both ends of the connection, Ed25519 is technically the better choice.

For the purposes of this guide — since you searched "creating RSA keys" — we'll focus on RSA. But we'll mention the Ed25519 command at the end for reference.

---

## Step 1: Generate Your RSA Key Pair

Open your terminal. On Linux or macOS, this is just Terminal. On Windows, use PowerShell, Windows Terminal, or Git Bash (all work fine).

bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"


Breaking that down:
- `-t rsa` — specifies RSA as the key type
- `-b 4096` — sets the key length to 4096 bits (the default is 3072; 4096 is more robust)
- `-C "your_email@example.com"` — a comment to help you identify the key later; use your email or a descriptive label like `"personal-laptop-2026"`

You'll see something like this:


Generating public/private rsa key pair.
Enter file in which to save the key (/home/youruser/.ssh/id_rsa):


**Press Enter** to accept the default location (`~/.ssh/id_rsa`). You can specify a different path if you're managing multiple key pairs — e.g., `/home/youruser/.ssh/dmit_vps_rsa` — which is actually good practice if you connect to several servers.

Next, you'll be prompted for a passphrase:


Enter passphrase (empty for no passphrase):


**Use a passphrase.** This encrypts the private key on disk. Even if someone grabs your laptop and pulls your `~/.ssh/` directory, they can't use the key without the passphrase. If you're setting up automated deployments where passphrase entry isn't practical, use `ssh-agent` (more on that below).

After confirming the passphrase, you'll see:


Your identification has been saved in /home/youruser/.ssh/id_rsa
Your public key has been saved in /home/youruser/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx your_email@example.com


You now have two files:
- `~/.ssh/id_rsa` — your private key (permissions should be `600`)
- `~/.ssh/id_rsa.pub` — your public key (safe to share)

---

## Step 2: Check the Permissions

This trips up a lot of people. SSH is picky about file permissions and will refuse to use a private key that's too permissive.

bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub


If you skip this step and your private key has world-readable permissions, SSH will throw an error like:


WARNING: UNPROTECTED PRIVATE KEY FILE!
Permissions 0644 for '/home/user/.ssh/id_rsa' are too open.


Just run those `chmod` commands and you're good.

---

## Step 3: Copy the Public Key to Your Server

This is where you need a server to copy the key *to*. If you're still shopping around, we'll get to that in a moment — DMIT.io has a few plans worth looking at.

Assuming you have a server with SSH access (currently via password), the easiest method is `ssh-copy-id`:

bash
ssh-copy-id -i ~/.ssh/id_rsa.pub username@your_server_ip


This command connects to your server, authenticates with your password one last time, and appends the public key to `~/.ssh/authorized_keys` on the server.

**If `ssh-copy-id` isn't available** (some minimal environments don't have it), do it manually:

bash
cat ~/.ssh/id_rsa.pub | ssh username@your_server_ip "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"


A bit ugly, but it works perfectly.

---

## Step 4: Test the Key-Based Login

Before you disable password authentication (next step), verify the key actually works:

bash
ssh -i ~/.ssh/id_rsa username@your_server_ip


If it connects without prompting for a password (just the passphrase if you set one), you're in. If it still asks for a password, something went wrong — check the `authorized_keys` file on the server and verify the permissions are correct.

---

## Step 5: Disable Password Authentication (Optional but Strongly Recommended)

Once keys are working, disabling password auth closes the door on brute-force attacks entirely.

On your server, edit the SSH daemon config:

bash
sudo nano /etc/ssh/sshd_config


Find and modify these lines:


PasswordAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys


Then restart SSH:

bash
sudo systemctl restart sshd


**Do not close your current SSH session** until you've verified you can open a new connection with your key. If you lock yourself out here, you'll need console access (most VPS providers offer this via their control panel).

---

## Step 6: Use ssh-agent for Passphrase Management

Typing your passphrase every time you connect gets old fast. `ssh-agent` solves this by holding your decrypted key in memory for your session.

bash
# Start the agent
eval "$(ssh-agent -s)"

# Add your key (will prompt for passphrase once)
ssh-add ~/.ssh/id_rsa


On macOS, you can add `--apple-use-keychain` to persist the passphrase across reboots:

bash
ssh-add --apple-use-keychain ~/.ssh/id_rsa


---

## Choosing the Right VPS for Running Your SSH-Secured Server

Here's the thing nobody mentions in SSH tutorials: the key setup is the easy part. The harder decision is what server you're securing.

If you're deploying anything that touches real users — a web app, a backend API, a private development environment — you want a VPS with reliable routing, decent bandwidth, and a provider that won't disappear in six months.

👉 [DMIT.io](https://www.dmit.io/aff.php?aff=18446) has been a solid choice in this space, particularly for users who need optimized routing to China or Southeast Asia, or just want a stable, performant server in Los Angeles, Hong Kong, Tokyo, or San Jose.

Their network routing isn't generic commodity bandwidth — the premium tiers run CN2 GIA (premium China routing) or CMIN2 (next-gen backbone), which matters significantly if latency to Asia is part of your use case.

---

## DMIT.io Plan Comparison

DMIT organizes their plans by data center location and routing tier. Here's a breakdown of currently available plans:

### Los Angeles — Premium (CN2 GIA Routing)

| Plan | CPU | RAM | SSD | Bandwidth | Price | Purchase |
|------|-----|-----|-----|-----------|-------|----------|
| LAX.Pro.WEE | 1 core | 1 GB | 20 GB | 500 GB/mo @ 500Mbps | $36.9/yr | 👉 [Get LAX.Pro.WEE](https://www.dmit.io/aff.php?aff=18446) |
| LAX.Pro.MALIBU | 1 core | 1 GB | 20 GB | 1 TB/mo @ 1Gbps | $49.9/yr | 👉 [Get LAX.Pro.MALIBU](https://www.dmit.io/aff.php?aff=18446) |
| LAX.Pro.PalmSpring | 2 cores | 2 GB | 40 GB | 2 TB/mo @ 2Gbps | $100/yr | 👉 [Get LAX.Pro.PalmSpring](https://www.dmit.io/aff.php?aff=18446) |

### Los Angeles — Eyeball (CMIN2 Routing)

| Plan | CPU | RAM | SSD | Bandwidth | Price | Purchase |
|------|-----|-----|-----|-----------|-------|----------|
| LAX.EB.TINY | 1 core | 1 GB | 20 GB | 600 GB/mo @ 1Gbps | See site | 👉 [Get LAX.EB.TINY](https://www.dmit.io/aff.php?aff=18446) |
| LAX.EB.STARTER | 1 core | 2 GB | 40 GB | 1.2 TB/mo @ 2Gbps | See site | 👉 [Get LAX.EB.STARTER](https://www.dmit.io/aff.php?aff=18446) |

### Hong Kong, Tokyo & San Jose

DMIT also offers Tier 1, Eyeball, and Pro routing plans in Hong Kong, Tokyo, and San Jose. These vary by location and bandwidth tier. 👉 [View all locations and plans](https://www.dmit.io/aff.php?aff=18446) on the DMIT site for current availability and pricing.

---

## Active Promo Codes

These were valid at the time of writing — always worth trying at checkout:

| Code | Discount | Applies To |
|------|----------|------------|
| `LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF` | 20% off (recurring) | LAX Eyeball, quarterly or annual billing |
| `HKG-T1-ANNUALLY-45OFF-RECUR` | 45% off (recurring) | Hong Kong Tier 1, annual billing |
| `2025-TYO-T1-HI-GSL-NON-MONTHLY-30OFF` | 30% off (recurring) | Tokyo Tier 1, quarterly or annual |
| `202510_HKG_TYO_PRO_20OFF_RECURRING` | 20% off (recurring) | HKG/TYO Pro plans, quarterly or annual |
| `SJC-Unmetered-Annually-30OFF` | 30% off | San Jose Unmetered, annual billing |

The recurring nature of these codes is the real value — the discount doesn't expire on renewal, it stacks every billing cycle.

---

## Putting It All Together: RSA Keys on a DMIT VPS

Once you've spun up a DMIT instance, the workflow is straightforward. They'll send you an IP and root credentials via email. Your first session will look like this:

bash
ssh root@YOUR_DMIT_IP


Immediately after logging in, run through the key deployment steps from above:

1. From your local machine: `ssh-copy-id -i ~/.ssh/id_rsa.pub root@YOUR_DMIT_IP`
2. Test: `ssh -i ~/.ssh/id_rsa root@YOUR_DMIT_IP`
3. Edit `/etc/ssh/sshd_config` and set `PasswordAuthentication no`
4. Restart sshd and confirm you can reconnect

At that point, your server is only accessible to whoever holds your private key. Brute-force bots can hammer the SSH port all they want — without the key, they're getting nowhere.

You can take this further with `fail2ban` to ban IPs after repeated failed attempts, or change the SSH port from the default `22` to something non-standard — but key-only authentication is the foundation everything else builds on.

---

## Bonus: Ed25519 Command for Reference

If you're setting up fresh infrastructure and want the modern key type:

bash
ssh-keygen -t ed25519 -C "your_email@example.com"


Everything else — the permissions, `ssh-copy-id`, disabling password auth, `ssh-agent` — works identically. Ed25519 keys are shorter but just as secure (actually more secure against certain attack classes). The tradeoff is that very old SSH clients may not support it, though anything running a modern OS is fine.

---

## Common Errors and Quick Fixes

**"Permission denied (publickey)"**

The server isn't accepting your key. Check:
- Is `~/.ssh/authorized_keys` on the server readable? (`chmod 600 ~/.ssh/authorized_keys`)
- Is the `~/.ssh/` directory permission `700`? (`chmod 700 ~/.ssh`)
- Did you add the *public* key (`.pub` file) and not the private one?
- Does `sshd_config` have `PubkeyAuthentication yes`?

**"WARNING: UNPROTECTED PRIVATE KEY FILE!"**

Your private key file permissions are too open. Fix with `chmod 600 ~/.ssh/id_rsa`.

**"Could not open a connection to your authentication agent"**

`ssh-agent` isn't running. Start it with `eval "$(ssh-agent -s)"`.

**Key passphrase prompt keeps appearing despite ssh-agent**

Your key wasn't added to the agent. Run `ssh-add ~/.ssh/id_rsa`.

---

## Final Thoughts

Creating RSA keys takes about two minutes once you know the commands. The part that actually takes thought is where you put those keys — and making sure the server at the other end is worth securing.

For most use cases, DMIT's LAX.Pro.WEE at $36.9/year is a reasonable entry point if you need China-optimized routing. If you're on a tighter budget and don't need premium routing, check the Eyeball series with the 20% recurring promo code — you end up with a genuinely solid machine for very little.

👉 [Browse all DMIT plans and current availability](https://www.dmit.io/aff.php?aff=18446) — stock on the popular tiers moves fast.

The keys you just created will work on any of them. Now go lock things down.
