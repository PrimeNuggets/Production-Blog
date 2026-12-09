---
title: Enemy Pathfinding and Obstacle Avoidance
author: Georgi
date: 2026-11-03
---
*Development notes through November 3, written retrospectively on December 9.*

Now that the spider and scorpion can chase you, the next problem is getting them around obstacles. With Vivian's procedural prop generation, there isn't much point in baking a NavMesh in the editor since we don't know where the props will end up.

I worked on baking the NavMesh at runtime and added a few raycasts (whiskers) in front of the enemies to help them steer around smaller obstacles. I also added a check for when an enemy gets stuck.

Building on the AI states Xavier and I worked on earlier, I made some changes to Wander, Search and Chase. Enemies now tend to wander near where they spawned, search around the last detected location and follow the lizard around obstacles rather than running straight into them.

I've been testing the NavMesh in my sandbox. It still needs to be hooked up in the main scene, so for now the enemies there rely on the raycasts for obstacle avoidance.
