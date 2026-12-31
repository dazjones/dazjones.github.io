---
title: "Designing a MagSafe stand"
date: 2026-12-31
draft: false
description: "Designing and 3D printing a compact, Braun-inspired MagSafe charging stand in OpenSCAD."
image: "magsafe-stand.webp"
imageAlt: "Magsafe stand on my desk"
tags:
  - 3D Printing
  - Design
---

I've recently been experimenting with MeshCore and LoRa radio. As part of that, I 3D printed a small enclosure with an aesthetic reminiscent of older Braun electronics. I liked the result enough to explore a similar design for other things around my desk.

A MagSafe charging stand seemed like a good place to start. I already had a charging puck and wanted something compact that would sit beneath my monitor.

## Design

With some help from ChatGPT, I built a parametric model in OpenSCAD. The design consists of two parts: an upright body that houses the charging puck and a separate foot.

I went through several iterations, adjusting the proportions and geometry before settling on a design I was happy with. I kept both components white, taking inspiration from the simple forms and understated appearance of the MeshCore enclosure.

## Printing

This was only my second project using PETG. I had a new spool of filament but no filament dryer, so I was slightly apprehensive about how it would print.

The foot took three attempts. The first two suffered from poor bed adhesion and lifting corners, but the third printed successfully after preheating the build plate for five minutes.

Overall, I'm pleased with how the PETG has turned out. My next project is already on the printer: a larger enclosure designed to house my Raspberry Pi home server and its associated hardware.

## The result

The finished stand is compact, stable and fits neatly into my existing desk setup. It isn't particularly complicated, nor does it need to be.

I'm enjoying the process of designing objects around my own requirements, particularly as I'm starting to develop a consistent design language across these smaller projects. There's something satisfying about having a collection of useful, everyday objects that you've made yourself.

{{< figure
    src="magsafe-stand-renders.webp"
    alt="Front, rear and side views of the MagSafe stand"
    caption="CAD renders of the MagSafe stand."
>}}

{{< figure
    src="nstv-ms01-product-shot.webp"
    alt="NSTV/MS01 MagSafe charging stand with Northstave branding"
    caption="NSTV/MS01 — AI-generated product visualisation based on the finished prototype."
>}}

{{< figure
    src="magsafe-stand.webp"
    alt="The finished white MagSafe stand with the MeshCore enclosure behind it"
    caption="The finished stand on my desk, alongside the MeshCore enclosure that inspired its design."
>}}