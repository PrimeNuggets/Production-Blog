---
title: Desert Props, Shaders and Movement
author: Georgi
date: 2026-11-23
---
*Development notes through November 23, written retrospectively on December 9.*

I've been spending more time on the art side of things recently. I modeled several variations of cacti, monoliths and ruins and made LODs for them. These are hooked into Vivian's procedural prop generation system. I went back to some of the cactus models afterward to make the transitions between LODs less noticeable.

I also worked on a sand dune shader based on a tutorial by NedMakesGames. The sand now has procedural wind ripples and changes color depending on the slope of the terrain. I've been experimenting with toon shading and outlines as well. I also added some movement to the lizard's hat.

I've been testing the game on my Legion Go and working on controller haptics, DualSense support and display settings.

Building on Xavier's movement system and landing angle checks, I added a short speed boost for successfully landing a backflip, along with sand particles and controller feedback. Xavier has also been working on the conditions for what counts as a successful trick. Hopefully this gives players more of a reason to do tricks while exploring the desert.

The lizard had a tendency to lose contact with the ground when surfing downhill, so I worked on keeping it grounded and smoothing out its turning. I also fixed some issues with the camera going through rocks and the lizard clipping into walls.

<iframe
  width="100%"
  height="480"
  src="https://www.youtube.com/embed/5f-JzhgmLgU"
  title="Lizard Wizard movement and collision"
  referrerpolicy="strict-origin-when-cross-origin"
  frameborder="0"
  allowfullscreen>
</iframe>
