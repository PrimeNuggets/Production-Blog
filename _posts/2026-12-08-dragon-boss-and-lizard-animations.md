---
title: Dragon Boss and Lizard Animations
author: Georgi
date: 2026-12-08
---
*Development notes through December 8, written retrospectively on December 9.*

Over Thanksgiving break I started working on the dragon boss, which has been a collaborative effort between Diego, Vivian and myself. Diego has been focusing on the dragon's pathfinding and health bar, while Vivian has been working on the fireballs and their flocking behavior.

I put together a sandbox with a rough arena to experiment with weak spots, hit detection and animations. I wanted to make use of our existing movement mechanics by allowing the player to jump on the dragon's head when its mouth is open.

I reused the vision and hearing systems Xavier and I worked on earlier in the semester and worked on the dragon's charge and flight phases. It flies around the arena before landing on one of the surrounding pillars.

I've also been building on Vivian's fireball implementation, adjusting how the fireballs spread out, curve toward the lizard and aim slightly ahead of its movement. These make use of Xavier's projectile system.

I finally got around to revisiting the lizard's animations. I added crawling animations that blend depending on its speed before transitioning into surfing. I redid the backflip so it holds onto its hat and made a tumbling animation for unsuccessful landings. Xavier helped sort out some issues with trick detection and momentum loss when tumbling. The tail also reacts to turning, jumping and landing now.

I also added fruit to the cacti. You can collect the lower fruit while surfing or use Xavier's spit spell to shoot down the ones further up. I wanted players to have another way of replenishing water while traveling between the oases Ibrahim worked on.

<iframe
  width="100%"
  height="480"
  src="https://www.youtube.com/embed/5f-JzhgmLgU"
  title="Lizard Wizard devlog"
  referrerpolicy="strict-origin-when-cross-origin"
  frameborder="0"
  allowfullscreen>
</iframe>
