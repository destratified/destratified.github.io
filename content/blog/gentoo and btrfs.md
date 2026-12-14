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

starting from scratch outline:

btrfs filesystem with snapper and grub-btrfs:

boot using a gentoo live image (easyist imho)
i follow a few pointers from [xmawja](https://gist.github.com/xmawja/da6a7ee664271631ae5cd4de0dc4f249)
and the gentoo handbook

i'm using a linux surface, so i start with a prompt and add DE/WM later

get gentoo installed using btrfs (i am not comfortable with lvm and crypt on the m$ surface working and even getting mokcert installed
and working yet - i did have that working on fedora tho, so i know its possible)

this is done at the beginning with a external mouse and keyboard and a usbc to usba hub

use bin kernel for initial boot

boot 

get eselect-repositories installed add guru waffle-builds
get git installed
create dir for all remote git repos at ~/projects/forge

get git repos

transfer dot files 