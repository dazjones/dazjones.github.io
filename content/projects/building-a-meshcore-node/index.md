---
title: "Building a MeshCore node"
date: 2027-01-01
description: "Building a small MeshCore node and exploring Scotland's growing mesh network."
image: "meshcore-node.webp"
imageAlt: "The completed MeshCore node in its current location."
tags: ["Radio", "MeshCore", "LoRa", "3D Printing"]
---

In my [previous post about radio](/posts/a-return-to-radio/), I mentioned that I'd ordered a couple of Heltec boards to experiment with MeshCore and Meshtastic. I've since spent a fair bit of time getting my first MeshCore node up and running.

The idea of exchanging messages without relying on an internet connection appealed to me. I hadn't realised just how much of a network already existed across Scotland.

I'm using an 868 MHz Heltec v4 board with the MeshCore companion firmware. It has a small integrated display and connects to my phone over Bluetooth.

I 3D printed a compact enclosure in white PETG using a [model from MakerWorld](https://makerworld.com/en/models/3669585-desktop-case-for-heltec-v4). It reminds me of some of the older Braun electronics and was the inspiration behind my [MagSafe charging stand](/projects/designing-a-magsafe-stand/). I initially printed a red accent button in PLA but when assembling things didn't quite line up.

{{< figure src="meshcore-case-printing.webp" alt="MeshCore enclosure components being 3D printed in white PETG." caption="Printing the enclosure in white PETG." >}}

I'm powering the Heltec over USB for now. I haven't bothered fitting a battery as I intend to keep it somewhere around the house.

{{< figure src="meshcore-printed-enclosure.webp" alt="Front view of the 3D-printed white Heltec enclosure with a red accent button." caption="Test fitting the enclosure before installing the Heltec board." >}}

I originally wanted to keep the node on my desk but had very little luck picking anything up from there. I spent some time trying different windows and shelves around the house. It's quite remarkable how much difference moving the antenna a few metres can make.

The node is now sitting on an upstairs shelf and, at the time of writing, I've discovered around 180 contacts, most of which are repeaters.

{{< figure src="meshcore-node.webp" alt="Assembled MeshCore node with its OLED display and antenna." caption="The completed MeshCore node in its current location." >}}

Those contacts stretch from Shetland all the way to Ireland. I'm obviously not reaching all of them directly, but I hadn't expected my view of the network to extend quite that far.

{{< figure
  src="meshcore-node-network.webp"
  alt="MeshCore network map showing 197 discovered nodes across Scotland, northern England and Ireland."
  caption="Nodes discovered across the MeshCore network."
  width="400"
>}}

## Improving reception

I'm still using the antenna that came with the Heltec board. I've ordered an alternative 868 MHz antenna and I'm interested to see how it performs.

I'd still like to get the node back onto my desk eventually. If the new antenna doesn't help much, I'm already looking at potential locations for an outdoor repeater.

I'd need to work out how to get power to it (solar seems to be the best option) and print a suitable weatherproof enclosure. I'm also still getting my head around antenna design and radio propagation, so there's plenty to keep me occupied.

Credit has to go to the folk at [ScotMesh](https://scotmesh.net) who have put a huge amount of work into the network across Scotland. If you're interested in getting started with mesh radio, their website is well worth a look.

{{< figure
  src="nstv-mc01-product-shot.webp"
  alt="Northstave NSTV/MC01 MeshCore companion device"
  caption="AI-generated product visualisation of the finished device."
>}}