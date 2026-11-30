# My Personal Homelab - Self-Hosted Infrastructure

This is not only my largest standing project, but my single biggest financial investment, time sink, and something that has helped me develop tools i've used to progress academically, and helped me land jobs. I started my first headless machine all the way back in high school, but the iteration of my first proper homelab started in early 2023. Meaning soon, it will be 4 years old!
<!-- Technology icons -->
i think proper brand logos here would be sick, like Intel, AMD, rosenwill, supermicro or the mb brand, asus, tripplite, WD, samsung, seagate, i think thats most of them

PVE, debian, ubuntu, windows, dashy, nginx, npm, jellyfin, ollama, docker, portainer,  snapotter, arr stack, paperless nginx, n8n, nocodb, jellyfin, dashy, pterodactyl, minecraft icon, caddy, immich, i think thats it for icons i need

## Project Overview

## The Story of a Nerd turned Homelabber
#### A simple, 24/7 Minecraft server
like most kids, when I was young I wanted to play minecraft with my friends! I had already used free services like artenos and hosting a lan server with hamachi, but I wanted a server that would be up all the time, and that wouldn't require running on my laptop 24/7. Luckily I had an old desktop that i turned into a server using Ubuntu. This existed under my desk for a while, until I realized ubuntu kinda used a lot of resources, so I switched over to just plain debian. With that, I had a multi keyboard/mouse/monitor setup on my desk, where i had two computers running since I wasn't sure how to use SSH yet. This of course changed over time, especially when I first moved to a proper remote-access based OS - Synology

#### Synology
This was a great starting point. I changed from windows to an unofficial installation of Synology DSM on non-Synology hardware. That allowed me to follow guides online but most importantly accomplished two things at once:
1: moved over to a headless machine, no longer had a "dual pc" setup on my desk, that was quite silly.
2: Synology uses a windows-like interface, a stepping stone I wanted as I wasn't ready for just CLI
Not only that, but after sinking my teeth into it, Synology's suite of apps were very helpful in discovering two huge components that stayed integral parts of my homelab: Docker and Tailscale
Docker is a container management tool, that allows you to deploy small instances of debian or bash containers that run applications like Nginx or Jellyfin, and also is widely used and maintained by an overwhelmingly large community. See a cool github repo? theres a solid chance its on Docker, and if its not, there is probably a request for it. Tailscale is a peer to peer tunnel vpn service, this allows me to communicate and access my server and machines as if i was on the same network at home, while being not at home. That way i can access my server at work, school, anywhere, without having to expose it to the internet. Not only that, but both of these tools are free for standard users. They contribute so much to the homelabbing community.

Though after a while, I moved to hosting a media server as well thought the open-source project [Jellyfin](https://jellyfin.org/)

This was great, up until I wanted to turn on transcoding. I purchased a GTX 1660 Super, put it into the computer, and realized this version of Synology was unable to recognize the GPU. This was due to the fact the specific DSM i chose was of a machine that did not have the ability to have a GPU. Evenetually, this required me to move on to a considerably more flexible, and more complicated, platform: Proxmox VE.

#### Proxmox - Present

Currently, PVE (Proxmox Virtual Environment) runs on all of my servers. This is a wonderful OS that acts as a hypervisor for virtual machines, allowing you to directly pass through hardware, and even entire busses straight from the motherboard to the containers of your choice. Proxmox also follows suit of being an open source, free for personal use project, and one I deeply support. 

## Hardware & Infrastructure

<img align="center" width="100%" src="homelab.png"/>

###Below are my machines and how they are purpose built, down to the CPU:
<!-- Hardware collage -->
#### "WHERE IT ALL STARTED"

I built this to be an all purpose Server/NAS. Researching and finding the Fractal Design Define R4 for it sleek and silent design, but primarily for its HDD space, front 5" bays, and MANY 140mm fan mounts. I then filled this up to the brim with BeQuiet! 140mm 2400  rpm fans, these allow for a significant amount of airflow while being very quiet, especially with the purpose built case. Onto the hardware, I chose this board for its amount of SATA controllers, ECC memory support, intel Xeon support, and price. I needed a board that supported a lot of RAM, my server grade CPU, and the amount of HDDs i wanted to throw in here. This fit it perfectly. The Xeon E5 1650 v4 with its 12 cores and 28 threads at 4ghz was a perfect balance of high core count for a diverse set of applications, and high core speed for game server hosting. Though it didn't excel at one or the other, it sat very nicely in the middle and began as the hub for my entire homelab.

Why your original server became your primary storage server, how you use TrueNAS, and why you've passed through entire SATA controllers.

#### "EPYC INVESTMENT"

This server spent a long time in the works. I ran out of HDD slots in my old case, I needed a higher core count for more processes i wanted to run, and after months of research, I put together this beast. It sits in a case that supports  12 hot swap bays, a Romed2t-D motherboard with 7x16 PCIE slots, over 1tb worth of ram support, and of course the amazing cpu itself, its EPYC 7763 (Note: the EPYC 7J13 is a slightly higher core speed specific rendition of the 7763, I purchased this because of its enhanced core speed). Over 200gb of ram and 64 cores of processing power allows me to run 30+ game servers, run significantly more streams for jellyfin, and the full pcie lanes allow me to aggregate my GPUs into one super computer for AI usage in containers that benifit from them like Immich and SnapOtter.

#### "GAMESERVER MULE"

This is a tiny server built specifically for its core speed. DDR5 Memory and an intel i9-12th gen allows for a clock speed of 5.2+, Games like Minecraft don't actually benefit much from core count, but rely much more heavily on core speed. This server was built to run my more ambitious public servers, to handle more players and interactions without causing a laggy experience for the end user.

<!-- Explain the purpose of each server -->

## Services & Applications

<!-- What you host and why -->

## Challenges & Lessons Learned

<!-- Two specific technical challenges -->
Migrating away from DSM because of hardware compatibility.

Learning PCI passthrough for GPUs and SATA controllers.

Managing ZFS pools and balancing redundancy against capacity.

Migrating Jellyfin while preserving user data.

Learning to expose publicly accessible services without unnecessarily exposing your internal infrastructure.
<!-- any of these -->


## Homelab Tour

<!-- Narrated video --> -> dashy, proxmox, portainer, truenas, ptero ez

## Future Plans

<!-- Short roadmap -->
