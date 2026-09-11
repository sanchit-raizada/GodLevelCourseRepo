# Daily Man Page Reading Order

Ek din ek command ka man page padhna hai. Order easy → hard, aur logically grouped rakha hai taaki concepts build hote jayein.

## Phase 1: Basics (Day 1–10) — File & Directory Navigation

| Day | Command | Kyu |
|-----|---------|-----|
| 1 | `man` | Man pages padhna hi seekh lo pehle |
| 2 | `ls` | Listing basics, flags samjho |
| 3 | `cd` | Navigation |
| 4 | `pwd` | Current path |
| 5 | `mkdir` | Directory banana |
| 6 | `rmdir` / `rm` | Delete karna, `-r`, `-f` flags dhyan se |
| 7 | `cp` | Copy, `-r`, `-p` |
| 8 | `mv` | Move/rename |
| 9 | `touch` | File create/timestamp update |
| 10 | `stat` | File metadata deep dive |

## Phase 2: Viewing & Editing Files (Day 11–20)

| Day | Command | Kyu |
|-----|---------|-----|
| 11 | `cat` | Basic viewing/concatenation |
| 12 | `less` | Pager — daily driver banega |
| 13 | `head` | Top lines |
| 14 | `tail` | Bottom lines, `-f` for logs |
| 15 | `nano` | Quick editing |
| 16 | `vim` | Proper editor, thoda time lagega |
| 17 | `file` | File type detect |
| 18 | `diff` | Compare files |
| 19 | `wc` | Word/line/byte count |
| 20 | `tree` (agar installed hai) | Directory structure visual |

## Phase 3: Text Processing (Day 21–30) — Yeh sabse zyada kaam ayega

| Day | Command | Kyu |
|-----|---------|-----|
| 21 | `grep` | Search — sabse important tool |
| 22 | `egrep` / `grep -E` | Extended regex |
| 23 | `sed` | Stream editing, find-replace |
| 24 | `awk` | Field-based text processing |
| 25 | `cut` | Column extraction |
| 26 | `sort` | Sorting |
| 27 | `uniq` | Duplicate handling |
| 28 | `tr` | Character translate |
| 29 | `xargs` | Command chaining, bahut powerful |
| 30 | `tee` | Output split karna |

## Phase 4: Permissions & Ownership (Day 31–36)

| Day | Command | Kyu |
|-----|---------|-----|
| 31 | `chmod` | Permissions |
| 32 | `chown` | Ownership |
| 33 | `chgrp` | Group ownership |
| 34 | `umask` | Default permission logic |
| 35 | `sudo` | Privilege escalation |
| 36 | `su` | User switching |

## Phase 5: Process & System Monitoring (Day 37–46)

| Day | Command | Kyu |
|-----|---------|-----|
| 37 | `ps` | Process list |
| 38 | `top` | Live monitoring |
| 39 | `htop` (agar installed) | Better top |
| 40 | `kill` | Process kill |
| 41 | `killall` | Name se kill |
| 42 | `nice` / `renice` | Priority control |
| 43 | `jobs` | Background jobs |
| 44 | `bg` / `fg` | Job control |
| 45 | `nohup` | Persistent background process |
| 46 | `systemctl` | Service management (agar systemd hai) |

## Phase 6: Networking (Day 47–56)

| Day | Command | Kyu |
|-----|---------|-----|
| 47 | `ping` | Basic connectivity |
| 48 | `curl` | HTTP requests — daily dev kaam |
| 49 | `wget` | Downloading |
| 50 | `ssh` | Remote login |
| 51 | `scp` | Secure copy |
| 52 | `rsync` | Sync files, bahut useful |
| 53 | `netstat` / `ss` | Network connections |
| 54 | `nslookup` / `dig` | DNS lookup |
| 55 | `ifconfig` / `ip` | Network interfaces |
| 56 | `traceroute` | Network path |

## Phase 7: Archiving & Compression (Day 57–61)

| Day | Command | Kyu |
|-----|---------|-----|
| 57 | `tar` | Archiving — flags yaad rakhna |
| 58 | `gzip` / `gunzip` | Compression |
| 59 | `zip` / `unzip` | Cross-platform archives |
| 60 | `find` | File searching — bahut deep tool hai |
| 61 | `locate` | Fast file search |

## Phase 8: Dev Tooling (Day 62–70)

| Day | Command | Kyu |
|-----|---------|-----|
| 62 | `git` | Overview pehle |
| 63 | `git-commit` | Commit specifics |
| 64 | `git-branch` | Branching |
| 65 | `git-log` | History |
| 66 | `diff3` / `git-diff` | Comparing changes |
| 67 | `npm` | Agar frontend kaam hai, daily use |
| 68 | `node` | Runtime flags |
| 69 | `env` | Environment variables |
| 70 | `export` | Shell variable exporting |

## Phase 9: Shell Scripting Foundations (Day 71–78)

| Day | Command | Kyu |
|-----|---------|-----|
| 71 | `bash` | Shell options overview |
| 72 | `alias` | Shortcuts |
| 73 | `history` | Command history |
| 74 | `chmod +x` context — `bash` scripting basics | Executable scripts |
| 75 | `cron` / `crontab` | Scheduling |
| 76 | `at` | One-time scheduled tasks |
| 77 | `test` | Conditional expressions |
| 78 | `echo` / `printf` | Output formatting nuances |

## Phase 10: Advanced/Deep Dive (Day 79+)

| Day | Command | Kyu |
|-----|---------|-----|
| 79 | `strace` | System call tracing |
| 80 | `lsof` | Open files/ports debugging |
| 81 | `df` | Disk usage |
| 82 | `du` | Directory size |
| 83 | `mount` | Filesystem mounting |
| 84 | `iptables` / `ufw` | Firewall basics |
| 85 | `man man` | Meta — man ke sections samajhna (1-8) |

---

**Note:** Roz `man <command>` chalao, poora mat ratna — sirf **SYNOPSIS**, **OPTIONS**, aur 2-3 **EXAMPLES** dhyan se padho. Baaki reference ke liye chhod do.
