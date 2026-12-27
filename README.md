# awesome-video-broadcasting
Curated list of awesome broadcasting tools, mostly open-source or very cost-effective.
- [Video Switchers](#video-switchers)
  - [OBS](#obs)
  - [vMix](#vmix-)
  - [Owncast](#owncast)
- [Live Streaming Encoders](#live-streaming-encoders)
  - [Datarhei Restreamer](#datarhei-restreamer)
  - [MistServer](#mistserver)
- [Graphics & Character Generators](#graphics--character-generators)
  - [CasparCG](#casparcg)
  - [Gimp](#gimp)
  - [Inkscape](#inkscape)
  - [Blender](#blender)
- [Video Editors](#video-editors)
  - [Blender](#blender-1)
  - [Kdenlive](#kdenlive)
  - [Davinci Resolve](#davinci-resolve-)
- [Playout & Scheduling](#playout--scheduling)
  - [Nebula Broadcast](#nebula-broadcast)
  - [SuperConductor](#superconductor)
  - [ffplayout](#ffplayout)
  - [ErsatzTV](#ersatztv)
- [Video Converters & Downloaders](#video-converters--downloaders)
  - [Handbrake](#handbrake)
  - [Shutter Encoder](#shutter-encoder)
  - [MeTube](#metube)
- [Audio Tools](#audio-tools)
  - [Audacity](#audacity)
  - [Reaper](#reaper-)
- [Tools](#tools)
  - [VLC](#vlc)
  - [DVBInspector](#dvbinspector)
  - [threefive](#threefive)
  - [VixWall NovaStar Port Calculator](#vixwall-novastar-port-calculator)
- [Libraries, APIs & Other Stuff](#libraries-apis--other-stuff)
  - [ffmpeg](#ffmpeg)
  - [caspar-connection](#caspar-connection)
  - [NGINX RTMP Module](#nginx-rtmp-module)
## Legend
| Type    | License                | Platform   |
| ------- | -----------------------| -----------|
| 🎛️ GUI  | ✅ Free & Open Source | 🪟 Windows |
| 💻 CLI  | 💰 Paid               | 🍎 macOS  |
| 🌐 Web  |                       | 🐧 Linux  |
|          |                      | 📱 Mobile  |
|          |                      | 🐳 Docker |
# Video Switching Software
## OBS
*Free and open source software for live streaming and screen recording*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://obsproject.com/

**Source:** https://github.com/obsproject/obs-studio

**Docs:** https://obsproject.com/help

## vMix
*Complete live video production and live streaming software solution*

**Type:** 🎛️ GUI 

**License:** 💰 Paid 

**Platforms:** 🪟 Windows

**Homepage:** https://www.vmix.com/

**Docs:** https://www.vmix.com/support/

## Owncast
*Free and open source live video and web chat server for use with existing popular broadcasting software.*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:**  🐧 Linux 🐳 Docker 

**Homepage:** https://owncast.online/

**Source:** https://github.com/owncast/owncast

**Docs:** https://owncast.online/docs/

# Live Streaming Encoders

## Datarhei Restreamer
*The Restreamer is a self-hosted streaming solution for ingesting one stream and outputting to multiple stream locations and format. Has a great, very user-friendly interface. A little difficult to set up if you aren't familiar with Docker containers but don't let that scare you away.*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🐧 Linux 🐳 Docker 

**Homepage:** https://datarhei.com/

**Source:** https://github.com/datarhei/restreamer

**Docs:** https://docs.datarhei.com/restreamer/

Instructions to help you get started:
``` markup
# Datarhei Restreamer instructions:
1. install Linux of choice. I have tested this in Ubuntu. If you aren't encoding with Nvidia, skip to step 6.
2. install nvidia drivers via
sudo apt-get update
sudo apt-get upgrade
sudo ubuntu-drivers install
3. Reboot. Then check drivers are installed with 'nvidia-smi'
4. Install Nvidia Container Toolkit
https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html#installing-with-apt
5. Reboot
6. Install Docker
https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository
7. Install Portainer
https://docs.portainer.io/start/install-ce/server/docker/linux
8. Start a Restreamer container for either Software, Nvidia CUDA, or Intel VAAPI Encoding
https://docs.datarhei.com/restreamer/installing/linux
***Make sure to add '--gpus=all' to the command to enable hardware support and '--restart=always' to ensure it comes back up after a restart:***
Software:
`sudo docker run --detach --restart=always --name ReAtlas --privileged --volume /opt/core/config:/core/config --volume /opt/core/data:/core/data --publish 8080:8080 --publish 8181:8181 --publish 1935:1935 --publish 1936:1936 --publish 6000:6000/udp datarhei/restreamer:latest`
Nvidia CUDA:
`sudo docker run --detach --restart=always --name core --privileged --gpus=all --volume /opt/core/config:/core/config --volume /opt/core/data:/core/data --publish 8080:8080 --publish 8181:8181 --publish 1935:1935 --publish 1936:1936 --publish 6000:6000/udp datarhei/restreamer:cuda-latest`
Intel VAAPI:
`sudo docker run --detach --restart=always --name core --privileged --volume /opt/core/config:/core/config --volume /opt/core/data:/core/data --publish 8080:8080 --publish 8181:8181 --publish 1935:1935 --publish 1936:1936 --publish 6000:6000/udp datarhei/restreamer:vaapi-latest`
9. Open restreamer at http://localhost:8080
```

## MistServer
*Streaming media toolkit for OTT (internet streaming)*

**Type:** 🌐 Web

**License:** ✅ Free & Open Source  

**Platforms:** 🐧 Linux  

**Homepage:** https://mistserver.org/

**Source:** https://github.com/DDVTECH/mistserver/

**Docs:** https://mistserver.org/documentation

# Graphics & Character Generators

## CasparCG
*CasparCG Server is a Windows and Linux software used to play out professional graphics, audio and video to multiple outputs. It has been in 24/7 broadcast production since 2006. 
Also useful for playout solutions. It doesn't have the best documentation.*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🐧 Linux  

**Homepage:** https://casparcg.com/

**Source:** https://github.com/casparcg

**Docs:** https://github.com/casparcg/help/wiki 

## Gimp
*Cross-platform image editor.*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://www.gimp.org/

**Source:** https://gitlab.gnome.org/GNOME/gimp

**Docs:** https://www.gimp.org/docs/

## Inkscape
*Free and open source vector graphics editor.*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://inkscape.org/

**Source:** https://github.com/inkscape/inkscape

**Docs:** https://inkscape.org/learn/

## Blender
*Free and open source 3D creation suite.*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://www.blender.org/

**Source:** https://projects.blender.org/blender/blender.git

**Docs:** https://www.blender.org/support/

# Video Editors

## [Blender](#Blender)
*Blender has a decent built-in video editor. Functions quite different than most video editors so it takes a bit of getting used to*

## Kdenlive
*Free and Open Source Video Editor*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://kdenlive.org/

**Source:** https://invent.kde.org/multimedia/kdenlive

**Docs:** https://kdenlive.org/support/

## Davinci Resolve
*Davinci Resolve is a very powerful video editor. There are both free and paid versions. The paid version is a one-time fee with lifetime updates. Highly recommend this if you can afford it.*

**Type:** 🎛️ GUI 

**License:** 💰 Paid

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://www.blackmagicdesign.com/products/davinciresolve

**Docs:** https://www.blackmagicdesign.com/products/davinciresolve/training

# Playout & Scheduling

## Nebula Broadcast
*Media asset management (MAM) and broadcast automation system.*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🐧 Linux  

**Homepage:** https://nebulabroadcast.com/

**Source:** https://github.com/nebulabroadcast/nebula

**Docs:** https://nebulabroadcast.com/doc/nebula/

## SuperConductor
*A playout client for Windows/Linux/macOS that will let you control [CasparCG](#CasparCG) Server, BMD ATEM, OBS Studio, vMix, OSC-compatible devices, HTTP (REST)-compatible devices, and more!*

**Type:** 🌐 Web

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://superfly.tv/

**Source:** https://github.com/SuperFlyTV/SuperConductor

## ffplayout
*Rust and ffmpeg based playout.*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://ffplayout.github.io/

**Source:** https://github.com/ffplayout/ffplayout

**Docs:** https://github.com/ffplayout/ffplayout/tree/master/docs

*If you have the willpower you should be able to [Compile your own version of ffmpeg with Blackmagic Decklink support](#Compile your own version of ffmpeg with Blackmagic Decklink support) and bring in Decklink sources as live inputs.*

## ErsatzTV
*Stream custom live channels using your own media*

**Type:** 🌐 Web

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  🐳 Docker 

**Homepage:** https://ersatztv.org/

**Source:** https://github.com/ErsatzTV/ErsatzTV

**Docs:** https://ersatztv.org/docs

# Video Converters & Downloaders

## Handbrake
*HandBrake is a open-source tool, built by volunteers, for converting video from nearly any format to a selection of modern, widely supported codecs.*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://handbrake.fr/

**Source:** https://github.com/HandBrake/HandBrake

**Docs:** https://handbrake.fr/docs

## Shutter Encoder
*A professional video compression tool accessible to all, mostly based on FFmpeg. Also has other useful tools like a YouTube downloader*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS

**Homepage:** https://www.shutterencoder.com/

**Source:** https://github.com/paulpacifico/shutter-encoder

**Docs:** https://www.shutterencoder.com/documentation/

## MeTube
*Self-hosted YouTube downloader (web UI for youtube-dl / yt-dlp)*

**Type:** 🌐 Web

**License:** ✅ Free & Open Source  

**Platforms:** 🐧 Linux  🐳 Docker 

**Source:** https://github.com/alexta69/metube

# Audio Tools

## Audacity
*Free and open-source digital audio editor and recording application software.*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://www.audacityteam.org/

**Source:** https://github.com/audacity/audacity

**Docs:** https://support.audacityteam.org/troubleshooting/missing-features#audacity-wiki

## Reaper
*Complete digital audio production application.*

**Type:** 🎛️ GUI 

**License:** 💰 Paid

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://www.reaper.fm/

**Docs:** https://www.reaper.fm/userguide.php

# Tools

## VLC
*Free and open-source, portable, cross-platform media player software and streaming media server.*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://www.videolan.org/vlc/

**Source:** https://github.com/videolan/vlc

**Docs:** https://docs.videolan.me/vlc-user/en/index.html

## DVBInspector
*DVB Inspector is an open-source DVB analyzer, written in java*

**Type:** 🎛️ GUI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://www.digitalekabeltelevisie.nl/dvb_inspector/

**Source:** https://github.com/EricBerendsen/dvbinspector

**Docs:** https://www.digitalekabeltelevisie.nl/dvb_inspector/usermanual.shtml

## threefive
*threefive is SCTE-35. threefive Parses SCTE-35 in every available format. MPEGTS, HLS, DASH. Yes.*

**Type:** 💻 CLI 

**License:** ✅ Free & Open Source  

**Platforms:** 🐧 Linux  

**Homepage:** https://git.futzu.com/

**Source:** https://github.com/futzu/threefive

## VixWall NovaStar Port Calculator
*Free, no-login browser utility for broadcast and live-production LED technicians to calculate NovaStar 1G Ethernet RJ45 port loading (8-bit 60 Hz 650k px/port, 10-bit HDR 320k px/port, 120 Hz half-load, closed-loop 2x hot backup), Cat6 cascade limits (<80 m copper / CVT10 fiber >80 m), and VX400–MX40 Pro controller tiers with printable horizontal S-chain PDF.*

**Type:** 🌐 Web

**License:** Free (No Login)

**Platforms:** 🌐 Web

**Homepage:** https://vixwall.com/tools/novastar-port-calculator

# Libraries, APIs & Other Stuff

## ffmpeg
*A complete, cross-platform solution to record, convert and stream audio and video.*

**Type:** 💻 CLI 

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://ffmpeg.org/

**Source:** https://github.com/FFmpeg/FFmpeg

**Docs:** https://ffmpeg.org/documentation.html

### Compile your own version of ffmpeg with Blackmagic Decklink support
https://gist.github.com/afriza/879fed4ede539a5a6501e0f046f71463

## caspar-connection
*node.js Javascript/TypeScript library for [CasparCG](#CasparCG) connection and commands.*

**Type:** 🌐 Web

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://superfly.tv/

**Source:** https://github.com/SuperFlyTV/casparcg-connection

**Docs:** https://superflytv.github.io/casparcg-connection/

# NGINX RTMP Module
*# NGINX-based Media Streaming Server*

**Type:** 🌐 Web

**License:** ✅ Free & Open Source  

**Platforms:** 🪟 Windows 🍎 macOS  🐧 Linux  

**Homepage:** https://nginx-rtmp.blogspot.com/

**Source:** https://github.com/arut/nginx-rtmp-module

**Docs:** https://github.com/arut/nginx-rtmp-module/wiki/Directives


