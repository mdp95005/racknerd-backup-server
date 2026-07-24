# RackNerd Backup Server Guide: Which VPS or Storage Server Plan to Pick, Real Pricing, and Step-by-Step Automated Backup Setup (Plus Current Promos)

Last month a buddy of mine lost three years of family photos because his "backup" was a single external drive sitting in the same room as his desktop. Power surge. Both died together. That's usually the moment people start searching "RackNerd backup server" — and land on a wall of confusing plan names, $10/year deals, and forum threads arguing over whether the cheap stuff actually works.

I've been running a RackNerd VPS as an offsite backup target for about two years now, spread across two of their datacenters, and I've also spec'd out the big 160TB storage server for a work project before going a different route. So instead of another generic "best VPS for backups" listicle, this is a working walkthrough of what RackNerd actually offers for backups, what each tier is good for, what it's bad at, and how to wire up automated rsync once you've ordered.

## What "RackNerd Backup Server" Actually Means

There is no product on RackNerd's site literally called a "backup server." When people search this term, what they usually mean is one of three things:

- A cheap KVM VPS (typically a yearly special) used as an offsite rsync target for another VPS, a home server, or a small app
- A large-storage dedicated server (the 160TB or 240TB specials) used as a serious archive target, file locker, or offsite mirror of an entire NAS
- A second RackNerd VPS in a different datacenter than the primary one, just to get geographic redundancy

All three are valid. The right answer depends on how much data you're protecting and how often it changes. A 30GB personal site does not need a 160TB server. A 12TB photo archive does not fit on a 20GB KVM special.

RackNerd itself leans into this use case — they explicitly recommend ordering another VPS in a different datacenter location than your primary, and even point to a specific $35/year 100GB storage VPS as the deal to grab for exactly this purpose.

## Why RackNerd Works as a Backup Target (And Where It Doesn't)

The honest pitch:

- **Price.** Yearly KVM VPS specials run from about $11/year to $120/year. For a backup target that mostly just sits there receiving rsync pushes, paying $5+/month at a "premium" provider is hard to justify.
- **Multiple datacenters.** They operate 20+ locations across North America, Europe, and Asia. For backups, that means you can put your primary server in Los Angeles and your backup in New York, or your primary in Chicago and your backup in Amsterdam — different power grids, different flood zones.
- **1Gbps port on every plan.** Even the $10.60/year Black Friday special gets a full gigabit. For rsync over SSH, that's plenty.
- **Full root access.** No "managed backup" upsell layered on top. You install Borg, Restic, rsync, whatever you want. Your box, your rules.
- **Instant setup.** VPS orders deploy in seconds. You can be running your first rsync within five minutes of paying.

Where RackNerd is weaker:

- **No built-in VPS snapshot/backup feature.** Unlike some pricier providers, RackNerd's KVM VPS doesn't have a "click to snapshot" button. You have to run your own backup software on top. That's fine if you already live in rsync/Borg/Restic, but it's a surprise for newcomers expecting one-click backups.
- **No refunds.** Their terms of service explicitly state no money-back guarantee. So if you order the wrong plan, you eat it. Order small first, scale up later.
- **Shared CPU on the small plans.** The yearly specials are shared-core KVM. Fine for a backup target (which is mostly idle), but if you're planning to run heavy dedup or encryption on the box itself, expect some IO and CPU variance.

## The Three Tiers of RackNerd Backup Server

Let me break down what to actually order, because the website throws a lot of options at you and most of them aren't relevant for backups.

### Tier 1 — Small-Yearly KVM VPS (Personal / Single-Site Backups)

This is what 90% of "RackNerd backup server" searchers actually want. You have a primary VPS (maybe also at RackNerd, maybe somewhere else), and you want a second cheap box in another datacenter to receive nightly rsync pushes.

Best picks in this tier:

- The Black Friday 2025 special at **$10.60/year** for 1GB RAM / 25GB SSD / 2TB bandwidth — if it's still in stock when you read this, grab it. Under a dollar a month.
- The standard special promo at **$21.99/year** for 1GB / 20GB SSD / 3TB bandwidth — the always-available fallback when BF stock is gone.
- The 100GB storage VPS at **$35/year** that RackNerd themselves recommend as a backup target. This is the one to grab if your primary VPS has 30–80GB of data you want to mirror — the storage size finally matches real-world backup needs, not just config files.

For anything under 100GB of source data, one of these three will cover you. Don't overthink it.

### Tier 2 — Mid-Range KVM VPS (Multi-Site / App + Backup on Same Box)

If you're backing up several sites, or running a small app on the same box where your backups land, step up to the 4GB–8GB yearly specials:

- **4 GB KVM VPS Special** — 3 vCPU, 60GB SSD, 4GB RAM, 7TB bandwidth, **$59.99/year**
- **6 GB KVM VPS Special** — 6 vCPU, 100GB SSD, 6GB RAM, 12TB bandwidth, **$89.99/year**
- **8 GB KVM VPS Special** — 7 vCPU, 150GB SSD, 8GB RAM, 20TB bandwidth, **$119.99/year**

At this size you can run BorgBackup with compression and dedup without IO choking, or run a small Nextcloud instance that doubles as your photo backup target. The 8GB/150GB plan is the sweet spot for a self-hosted "personal cloud plus backup" combo.

### Tier 3 — Storage Dedicated Servers (Real Archive / NAS Offsite / 10TB+)

This is where RackNerd quietly runs one of the better deals on the internet for serious backup capacity. Their storage server specials:

- **160TB Storage Server Special** — Dual Xeon E5-2640 v2, 64GB RAM, 256GB SSD + 10×16TB HDD, hardware RAID with BBU, 200TB monthly transfer, /29 IPv4 (5 usable IPs), Los Angeles DC-02 — **$389/month** via the special order link (standard pricing on the public dedicated-servers page is $479/month)
- **240TB Storage Server Special** — Dual Xeon E5-2630Lv2, 128GB RAM, 120GB SSD + 24×10TB HDD, hardware RAID, 200TB transfer, /29 IPv4, Utah datacenter — **$539/month**

These are bare metal, fully dedicated, with IPMI access. You can configure any RAID level (or JBOD), install any OS, and treat the box as your own private offsite NAS. For a small business doing nightly image-level backups of 5–10 employee machines, or a media shop archiving raw footage, the 160TB at $389/month is genuinely hard to beat — same capacity at any of the big public cloud providers would cost several times that, before egress fees.

The current promo code **15OFFDEDI** also knocks 15% off for life on all dedicated servers, which would bring the 160TB special down to roughly $330/month recurring.

## Full RackNerd Backup Plan Comparison

Here's the at-a-glance table. Pricing is what's listed on RackNerd's site right now; bandwidth is monthly premium transfer; storage is RAID-10 SSD unless noted.

| Plan | RAM | CPU | Storage | Bandwidth | Price | Order |
|---|---|---|---|---|---|---|
| 1 GB KVM VPS (Black Friday 2025) | 1 GB | 1 vCPU | 25 GB SSD | 2 TB | $10.60/year |  [Grab this deal](https://bit.ly/RacKnerd) |
| 2.5 GB KVM VPS (Black Friday 2025) | 2.5 GB | 2 vCPU | 45 GB SSD | 3 TB | $18.66/year |  [Grab this deal](https://bit.ly/RacKnerd) |
| 4 GB KVM VPS (Black Friday 2025) | 4 GB | 3 vCPU | 65 GB SSD | 6.5 TB | $29.98/year |  [Grab this deal](https://bit.ly/RacKnerd) |
| 6 GB KVM VPS (Black Friday 2025) | 6 GB | 5 vCPU | 100 GB SSD | 10 TB | $44.98/year |  [Grab this deal](https://bit.ly/RacKnerd) |
| 8 GB KVM VPS (Black Friday 2025) | 8 GB | 6 vCPU | 150 GB SSD | 20 TB | $62.49/year |  [Grab this deal](https://bit.ly/RacKnerd) |
| 1 GB KVM VPS Special | 1 GB | 1 vCPU | 20 GB SSD | 3 TB | $21.99/year |  [Grab this deal](https://bit.ly/RacKnerd) |
| 2 GB KVM VPS Special | 2 GB | 2 vCPU | 35 GB SSD | 5 TB | $35.99/year |  [Grab this deal](https://bit.ly/RacKnerd) |
| 4 GB KVM VPS Special | 4 GB | 3 vCPU | 60 GB SSD | 7 TB | $59.99/year |  [Grab this deal](https://bit.ly/RacKnerd) |
| 6 GB KVM VPS Special | 6 GB | 6 vCPU | 100 GB SSD | 12 TB | $89.99/year |  [Grab this deal](https://bit.ly/RacKnerd) |
| 8 GB KVM VPS Special | 8 GB | 7 vCPU | 150 GB SSD | 20 TB | $119.99/year |  [Grab this deal](https://bit.ly/RacKnerd) |
| 100 GB Storage VPS (RackNerd-recommended backup target) | — | — | 100 GB | — | $35/year |  [Order the 100GB backup VPS](https://my.racknerd.com/aff.php?aff=11397&pid=874) |
| 512 MB KVM VPS (yearly) | 512 MB | 1 vCPU | 30 GB SSD | 500 GB | $26.99/year |  [Order this VPS](https://my.racknerd.com/aff.php?aff=11397&pid=1) |
| 1 GB KVM VPS (monthly) | 1 GB | 2 vCPU | 50 GB SSD | 1 TB | $17.99/month |  [Order this VPS](https://my.racknerd.com/aff.php?aff=11397&pid=20) |
| 2 GB KVM VPS (monthly) | 2 GB | 3 vCPU | 75 GB SSD | 2 TB | $20.59/month |  [Order this VPS](https://my.racknerd.com/aff.php?aff=11397&pid=21) |
| 4 GB KVM VPS (monthly) | 4 GB | 4 vCPU | 130 GB SSD | 3 TB | $24.59/month |  [Order this VPS](https://my.racknerd.com/aff.php?aff=11397&pid=22) |
| 6 GB KVM VPS (monthly) | 6 GB | 5 vCPU | 170 GB SSD | 4 TB | $27.59/month |  [Order this VPS](https://my.racknerd.com/aff.php?aff=11397&pid=23) |
| 8 GB KVM VPS (monthly) | 8 GB | 6 vCPU | 220 GB SSD | 5 TB | $36.59/month |  [Order this VPS](https://my.racknerd.com/aff.php?aff=11397&pid=24) |
| 12 GB KVM VPS (monthly) | 12 GB | 7 vCPU | 300 GB SSD | 6 TB | $55.99/month |  [Order this VPS](https://my.racknerd.com/aff.php?aff=11397&pid=25) |
| 160TB Storage Server Special | 64 GB | Dual Xeon E5-2640 v2 (16c/32t) | 256GB SSD + 10×16TB HDD | 200 TB | $389/month (special) / $479 (standard) |  [Order the 160TB storage server](https://my.racknerd.com/aff.php?aff=11397&pid=526) |
| 240TB Storage Server Special | 128 GB | Dual Xeon E5-2630Lv2 (12c/24t) | 120GB SSD + 24×10TB HDD | 200 TB | $539/month |  [Order the 240TB storage server](https://my.racknerd.com/aff.php?aff=11397&pid=644) |

👉 [Compare all current RackNerd deals and pick the plan that fits your backup size](https://bit.ly/RacKnerd)

A note on the Black Friday rows: those prices were tied to a promotional batch and stock may be limited or sold out by the time you read this. If the BF order page shows "0 Available," fall back to the standard yearly Specials (the next five rows) — they're a few dollars more but always in stock.

## How to Choose Based on What You're Backing Up

Quick decision framework:

- **Backing up a single small website or a single VPS under 30GB** → 1GB KVM Special at $21.99/year, or the 100GB Storage VPS at $35/year if you want headroom
- **Backing up 2–5 small sites, or a VPS with 30–80GB of data** → 100GB Storage VPS at $35/year, or step up to the 4GB Special at $59.99/year if you also want to run Borg with dedup on the box
- **Running a self-hosted Nextcloud / photo backup / small app plus a backup target on the same box** → 8GB KVM Special at $119.99/year
- **Offsite copy of a home NAS in the 1–10TB range** → Tricky gap. RackNerd's VPS maxes out at 300GB SSD. You'd need to either chain multiple VPSes (ugly) or jump to a storage dedicated server (overkill for 1TB). For 5TB+ you're better off waiting for one of their larger-storage specials to appear, or going storage dedicated.
- **Business-grade archive, 50TB+ of footage / VM images / customer data** → 160TB Storage Server Special at $389/month (or about $330/month with 15OFFDEDI). Cheapest serious-capacity bare-metal backup target I'm aware of from any reputable provider.

## Setting Up Automated Backups on Your RackNerd Backup Server

Once you've ordered, here's the simplest setup that actually works. This is essentially the rsync + cron method RackNerd walks through in their own knowledge base — five minutes if you've done it before, maybe fifteen the first time.

The goal: every night at 2 AM, your primary server pushes a full file copy to your RackNerd backup VPS over SSH.

### Step 1 — Order your backup VPS in a different datacenter than your primary

If your main box is in Los Angeles, order the backup in New York or Amsterdam. Different power, different network, different failure modes.

### Step 2 — Make sure rsync is installed on both servers

bash
# CentOS / AlmaLinux / Rocky
sudo yum install rsync -y

# Ubuntu / Debian
sudo apt-get update && sudo apt-get install rsync -y


### Step 3 — Generate an SSH key on the primary and copy it to the backup

bash
ssh-keygen -t rsa -b 4096
# Press Enter through all prompts — no passphrase, since cron runs unattended

ssh-copy-id root@backup-vps-ip
# Enter the backup server's root password when prompted


After this, the primary can SSH into the backup without a password.

### Step 4 — Create the backup destination on the backup VPS

Log into the backup VPS and create a folder to receive the data:

bash
mkdir -p /home/backup


### Step 5 — Add the nightly rsync cron job on the primary server

Run this on the primary, replacing `backup-vps-ip` with your backup VPS's actual IP:

bash
(crontab -l 2>/dev/null; echo "0 2 * * * rsync -avz --delete --exclude={'/dev/*','/proc/*','/sys/*','/tmp/*','/run/*','/mnt/*','/media/*','/lost+found'} -e ssh / root@backup-vps-ip:/home/backup") | crontab -


Verify it took:

bash
crontab -l


You should see the rsync line listed.

That's it. Every night at 2 AM, your primary will push a full file-level mirror to the backup. First run takes a while because it's copying everything; subsequent runs only sync changes.

### Step 6 — Know the limitations before you rely on it

This is a working backup, not a perfect one. A few caveats worth knowing up front:

- **No error notifications.** If the backup server is down or out of disk, cron silently fails. You won't know until you check.
- **`--delete` mirrors deletions.** If you accidentally `rm -rf` something on the primary at 1:59 AM, the 2:00 AM sync will dutifully delete it from the backup too. For real protection against accidental deletion, use Borg or Restic instead — both keep historical snapshots.
- **No disk-space checks.** The script doesn't verify the backup has room. Run `df -h` on the backup VPS weekly.
- **Single retention version.** This gives you "what the primary looks like right now," not "what it looked like last week." For versioned backups, swap rsync for BorgBackup (`borg create` keeps deduplicated snapshots indefinitely).

For a more durable setup, install Borg on both ends, replace the cron line with a `borg create` command, and get infinite deduplicated version history in roughly the same amount of disk.

👉 [Start with the 100GB backup VPS at $35/year](https://my.racknerd.com/aff.php?aff=11397&pid=874) — it's the configuration RackNerd themselves point to for this exact use case.

## Current RackNerd Promotions Worth Knowing

A few real, currently-advertised promos to factor into your decision:

- **15OFFDEDI** — 15% off for life on all dedicated servers. Brings the 160TB storage server from $389/month to about $330/month recurring. Apply at checkout.
- **Black Friday 2025 batch** — The yearly VPS specials from $10.60/year are still listed on RackNerd's promo page; if stock shows available, that's the cheapest entry point RackNerd has offered.
- **Yearly Special Promos** — The standing $21.99/year through $119.99/year VPS deals are always-available fallbacks. Slightly more than BF pricing, but you can order any day.

Side note: RackNerd also throws one-off specials throughout the year — New Year, July 4th, back-to-school, Black Friday, Cyber Monday, sometimes Chinese New Year. If you can wait a few weeks for the next holiday, you'll usually catch a fresh batch of yearly deals at the low end.

👉 [See all current RackNerd promotions and pick a plan](https://bit.ly/RacKnerd)

## Common Questions About Using RackNerd as a Backup Server

**Does RackNerd offer built-in VPS snapshots or backups?**

No. KVM VPS plans don't include a one-click snapshot feature. You're expected to run your own backup software (rsync, Borg, Restic, etc.) on top. Their shared and reseller hosting plans do include free daily offsite backups via JetBackup with a 30-day retention period, but that's only for the cPanel shared hosting tier, not VPS.

**Can I get a refund if I order the wrong plan?**

No. RackNerd's terms of service explicitly state no money-back guarantee and no refunds. Order the smallest plan that fits your needs first, confirm it works for your use case, then upgrade later — VPS plan upgrades are handled in place, with about a minute of downtime for a reboot and no reinstall needed.

**Which datacenter should I pick for a backup server?**

Whichever one is furthest from your primary server. If primary is in Los Angeles, pick New York, Atlanta, or Amsterdam for the backup. The whole point of an offsite backup is geographic separation — same-city backups share power grid and flood risk.

**Is the 1GB / $10.60/year Black Friday plan actually enough for a backup server?**

For config files, dotfiles, a small website's web root, or a Docker compose setup — yes, easily. The 25GB SSD and 2TB bandwidth are plenty for nightly text-file rsync. It's not enough if you're backing up databases with binary payloads, media files, or anything over about 20GB.

**Does RackNerd support IPv6?**

Yes, up to 100 free IPv6 addresses on request in Los Angeles and France locations. Open a support ticket after ordering and they'll allocate them. Other locations are adding IPv6 support over time.

**How long does it take for the VPS to be activated?**

KVM VPS orders are instantly deployed after payment — you'll have root credentials within seconds. Dedicated servers, including the storage specials, typically take under 48 hours since they're physical machines that need to be racked and the OS installed.

## The Honest Bottom Line

If you came here searching for "RackNerd backup server," the short version: order the **100GB Storage VPS at $35/year** if you're backing up a single VPS or a few small sites, or order the **160TB Storage Server Special at $389/month** (use **15OFFDEDI** for 15% off for life) if you're doing serious archive work.

For everything in between — the 2–10TB range — RackNerd has a gap in their lineup that you'll need to bridge with either multiple VPSes or by jumping to a full storage server. That's the one honest limitation worth knowing before you order.

Set up rsync + cron for the simple case, swap in Borg if you want versioned snapshots, and put the backup in a different datacenter than your primary. That's the whole playbook.

👉 [Head to RackNerd and grab the plan that fits your backup size](https://bit.ly/RacKnerd)
