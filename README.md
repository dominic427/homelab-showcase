# My Personal Homelab - Self-Hosted Infrastructure

<p align="center">
  <img width="90%" src="assets/horizonatalemptyrack.png" alt="My empty server rack"/>
  <br>
  <img width="44.5%" src="assets/rack1.png" alt="Populated homelab rack"/>
  <img width="44.5%" src="assets/rack2.png" alt="Homelab networking and servers"/>
  <br>
  <sub><i>From an empty rack to my own little data center.</i></sub>
</p>

This is not only my largest standing project, but my single biggest financial investment, time sink, and something that has helped me develop tools i've used to progress academically, and helped me land jobs. I started my first headless machine all the way back in high school, but the iteration of my first proper homelab started in early 2023. Meaning soon, it will be 4 years old!
<!-- Technology icons -->
<!-- i think proper brand logos here would be sick, like Intel, AMD, rosenwill, supermicro or the mb brand, asus, tripplite, WD, samsung, seagate, i think thats most of them --> 

<!-- PVE, debian, ubuntu, windows, dashy, nginx, npm, jellyfin, ollama, docker, portainer,  snapotter, arr stack, paperless nginx, n8n, nocodb, jellyfin, dashy, pterodactyl, minecraft icon, caddy, immich, i think thats it for icons i need -->


## The Story of a Nerd turned Homelabber
#### A simple, 24/7 Minecraft server
like most kids, when I was young I wanted to play minecraft with my friends! I had already used free services like Aternos and hosting a lan server with hamachi, but I wanted a server that would be up all the time, and that wouldn't require running on my laptop 24/7. Luckily I had an old desktop that i turned into a server using Ubuntu. This existed under my desk for a while, until I realized ubuntu kinda used a lot of resources, so I switched over to just plain debian. With that, I had a multi keyboard/mouse/monitor setup on my desk, where i had two computers running since I wasn't sure how to use SSH yet. This of course changed over time, especially when I first moved to a proper remote-access based OS - Synology

#### Synology
This was a great starting point. I changed from windows to an unofficial installation of Synology DSM on non-Synology hardware. That allowed me to follow guides online but most importantly accomplished two things at once:
1: moved over to a headless machine, no longer had a "dual pc" setup on my desk, that was quite silly (pictured at the bottom of section).
2: Synology uses a windows-like interface, a stepping stone I wanted as I wasn't ready for just CLI
Not only that, but after sinking my teeth into it, Synology's suite of apps were very helpful in discovering two huge components that stayed integral parts of my homelab: Docker and Tailscale
Docker is a container management tool, that allows you to deploy small instances of debian or bash containers that run applications like Nginx or Jellyfin, and also is widely used and maintained by an overwhelmingly large community. See a cool github repo? there's a solid chance its on Docker, and if its not, there is probably a request for it. Tailscale is a peer to peer tunnel vpn service, this allows me to communicate and access my server and machines as if i was on the same network at home, while being not at home. That way i can access my server at work, school, anywhere, without having to expose it to the internet. Not only that, but both of these tools are free for standard users. They contribute so much to the homelabbing community.

Though after a while, I moved to hosting a media server as well through the open-source project [Jellyfin](https://jellyfin.org/)

This was great, up until I wanted to turn on transcoding. I purchased a GTX 1660 Super, put it into the computer, and realized this version of Synology was unable to recognize the GPU. This was due to the fact the specific DSM i chose was of a machine that did not have the ability to have a GPU. Eventually, this required me to move on to a considerably more flexible, and more complicated, platform: Proxmox VE.

<p align="center">
  <img width="65%" src="assets/old.png" alt="My original dual-computer desk setup"/>
  <br>
  <sub><i>My original setup, back before I learned the wonders of SSH.</i></sub>
</p>

#### Proxmox - Present

Currently, PVE (Proxmox Virtual Environment) runs on all of my servers. This is a wonderful OS that acts as a hypervisor for virtual machines, allowing you to directly pass through hardware, and even entire busses straight from the motherboard to the virtual machines of your choice. Proxmox also follows suit of being an open source, free for personal use project, and one I deeply support. 

## Hardware & Infrastructure

<p align="center">
  <img width="100%" src="assets/homelab.png" alt="My homelab hardware and server specifications"/>
</p>

### Below are my machines and how they are purpose built, down to the CPU:
<!-- Hardware collage -->
#### "WHERE IT ALL STARTED"

I built this to be an all purpose Server/NAS. Researching and finding the Fractal Design Define R4 for its sleek and silent design, but primarily for its HDD space, front 5.25" bays, and MANY 140mm fan mounts. I then filled this up to the brim with BeQuiet! 140mm 2400  rpm fans, these allow for a significant amount of airflow while being very quiet, especially with the purpose built case. Onto the hardware, I chose this board for its amount of SATA controllers, ECC memory support, intel Xeon support, and price. I needed a board that supported a lot of RAM, my server grade CPU, and the amount of HDDs i wanted to throw in here. This fit it perfectly. The Xeon E5 1650 v4 with its 6 cores and 12 threads at 4ghz was a perfect balance of high core count for a diverse set of applications, and high core speed for game server hosting. Though it didn't excel at one or the other, it sat very nicely in the middle and began as the hub for my entire homelab.

<p align="center">
  <img width="45%" src="assets/ognas.png" alt="Original Xeon-based server"/>
  <br>
  <sub><i>The internals of my first purpose-built server and NAS.</i></sub>
</p>

#### "EPYC INVESTMENT"

This server spent a long time in the works. I ran out of HDD slots in my old case, I needed a higher core count for more processes i wanted to run, and after months of research, I put together this beast. It sits in a case that supports  12 hot swap bays, an	ASRock Rack ROMED8-2T motherboard with 7x16 PCIe slots, over 1tb worth of RAM support, and of course the amazing CPU itself, its EPYC 7763 (Note: The EPYC 7J13 is a cloud-oriented variant of the 7763, developed for Oracle Cloud Infrastructure, with a slightly higher base clock of 2.55 GHz compared to the 7763's 2.45 GHz. I specifically purchased this variant for its enhanced core speed). Over 200gb of RAM and 64 cores of processing power allows me to run 30+ game servers, run significantly more streams for Jellyfin, and the full PCIe lanes allow me to aggregate my GPUs into one super computer for AI usage in containers that benefit from them like Immich and SnapOtter.

<p align="center">
  <img width="40%" src="assets/nocooler.png" alt="AMD EPYC processor installed in the ROMED8-2T motherboard"/>
  <img width="40%" src="assets/cooler.png" alt="EPYC server assembled with cooling and GPU"/>
  <br>
  <sub><i>Building my EPYC server, before and after installing its cooling solution & various internals.</i></sub>
</p>

#### "GAMESERVER MULE"

This is a tiny server built specifically for its core speed. DDR5 Memory and an intel i9-12th gen allows for a clock speed of 5.2ghz, Games like Minecraft don't actually benefit much from core count, but rely much more heavily on core speed. This server was built to run my more ambitious public servers, to handle more players and interactions without causing a laggy experience for the end user.

<!-- Explain the purpose of each server -->

## Services & Applications

### Mainly I use these applications across my servers:

#### Portainer
- A web dashboard for docker containers, makes managing and deploying docker containers very easy

#### Tailscale
- Secure remote access

#### Pterodactyl
- I use this for all game server hosting, one of the easiest ways to manage multiple game servers, and a wonderful community behind it

#### Jellyfin
- I host a media site with over 10k pieces of media, amounting to over 25TB of data, something I share with my friends and family

#### Immich
- A self-hostable google-photos-alike

#### Dashy
- A very easy to manage dashboard for my services, allowing me to access all the web dashboards much faster rather than memorizing the IP of each service I have.
<!-- What you host and why -->

## Homelab Tour

<p align="center">
  <a href="https://www.youtube.com/watch?v=OVUK7EnbaFg" target="_blank" >
    <img width="75%" src="https://img.youtube.com/vi/OVUK7EnbaFg/maxresdefault.jpg" alt="Watch Project Demonstration"/>
  </a>
  <br>
  <a href="https://www.youtube.com/watch?v=OVUK7EnbaFg"  target="_blank">
    <strong>Watch me talk about my server!</strong>
  </a>
  <br>
  <sub>Ctrl + Click to open in a new tab.</sub>
</p>

## Future Plans & Milestones

- [x] Build a dedicated enterprise-grade EPYC server
- [x] Build a dedicated high-clock-speed game server
- [x] Centralize access to self-hosted services through Dashy
- [x] Implement hardware-accelerated media transcoding
- [ ] Expand EPYC server memory capacity to 1TB
- [ ] Expand storage capacity with additional high-capacity HDDs (**important,I'mat 98% full**)
- [ ] Improve backup and disaster recovery infrastructure
- [ ] Improve network and service monitoring
- [ ] Continue developing and hosting tools for friends and communities â­

