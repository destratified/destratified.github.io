+++
title = "gentoo and btrfs"
date = "2026-10-02"

[taxonomies]
tags = ["gentoo", "btrfs"]
+++

# gentoo and btrfs 
 ## 08:03

### updating
***this is a work in progress - i shit-canned my whole install wiped and restarted from scratch.  WHY? well, after looking at how many OS's DE MW etc were OK with LLM contributions, i sought a new path. current approach which is working that i will update this with here:***
- btrfs filesystem
- gentoo w/ openRC- no-multilib profile
- snapper
- grub-btrfs
- sddm login w/ niceness
- niri WM
- bluetooth
- networkmanager
- waybar
- laptop stuff - power 
- my apps

***what i'm still trying to get working:***
- screenlock - swaylock maybe?
- brighnessctl for keyboard illumination
- prettier waybar or alternative
- sound - shows in soundbar but pavucontrol not working

______________

starting from scratch:
btrfs filesystem with snapper and grub-btrfs