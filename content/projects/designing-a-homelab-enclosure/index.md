---
title: "Designing a home lab enclosure"
date: 2027-01-01
description: "Designing and 3D printing an enclosure to bring the various components of my Raspberry Pi home server together."
image: "nstv-hs01-thumbnail.webp"
imageAlt: "Product visualisation based on the original CAD model."
tags: ["Raspberry Pi", "3D Printing", "Self-Hosting"]
---

I use a Raspberry Pi 4 to run various services around the house, including the [backups I wrote about at the end of last year](/posts/2026-technology-privacy-and-ownership/). Over time, the shelf it sits on has become a collection of drives, cables, adapters and a Zigbee coordinator.

There wasn't anything particularly wrong with the setup. It just looked a bit of a mess.

The server consists of a few fairly standard components:

- Raspberry Pi 4 (8GB)
- PNY CS900 SSD
- Seagate 4TB external hard drive
- Sonoff Zigbee coordinator

Putting the Pi in another case wouldn't really solve the problem. I wanted to house the other components and their cabling as well.

I only had around 12cm of vertical space on the shelf, so the enclosure needed to be fairly shallow. I wanted to be able to access the hardware without taking the whole thing apart, allow for ventilation and hide as much of the cabling as possible.

I've been experimenting with the design of some older Braun electronics recently, both with my [MeshCore device](/projects/building-a-meshcore-node/) and the [MagSafe stand](/projects/designing-a-magsafe-stand/). I wanted the enclosure to have a similar appearance, so I've kept the design quite simple.

{{< figure
  src="home-lab-enclosure-cad.webp"
  alt="Assembled and exploded CAD views of the Raspberry Pi home lab enclosure."
  caption="CAD renders showing the enclosure, ventilated lid and removable rear cable panel."
>}}

I printed the base, lid and rear panel separately using white PETG. The base alone took just under seven hours to print.

Being able to design an enclosure around the hardware I already have is one of the things I'm enjoying about 3D printing. In this case, I could make use of the available shelf space rather than trying to find something off the shelf that would fit.

{{< figure
  src="home-lab-enclosure-printing.webp"
  alt="The home lab enclosure base printed in white PETG on the Elegoo build plate."
  caption="The enclosure base on the print bed after nearly seven hours of printing."
>}}


The Raspberry Pi is still doing exactly what it was doing before. I've not upgraded the hardware or changed any of the services running on it. 

Final bits to do are purchase and attach rubber feet to help with airflow under the enclosure, and install a 3mm LED at the front panel to show power status. I've put the components in for now, and am monitoring the temperature and ventilation. I'll update the post with photos of the finished product once it's complete.

{{< figure
  src="nstv-hs01-product-shot.webp"
  alt="NSTV/HS01 home lab enclosure with Northstave branding and an illuminated white power indicator."
  caption="NSTV/HS01 — AI-generated product visualisation based on the original CAD model."
>}}
