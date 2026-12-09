---
title: Audio Manager and Sound Effects
author: Georgi
date: 2026-11-17
---
*Development notes through November 17, written retrospectively on December 9.*

I finally got around to adding some audio to the game. I made an AudioManager prefab that stays between scenes and lets us play music and sound effects by name. I added fades when looping or switching between songs so the music doesn't cut abruptly.

I came across some music by [Sara Garrard](https://sonatina.itch.io/) that I thought fit the game quite well. I've picked out a few tracks for exploration, combat and quieter moments.

I also hooked up a few sound effects to Xavier's spell system. There is a water drip when you cast the spell and a splash when the projectile hits something. Thanks to Ibrahim for helping find sound effects. The ones we've been using are from Pixabay (Universfield, Spanrucker and Sondangsirait419).

For now the audio is fairly basic. I'd like to look into 3D sound and give the player control over the volume in the pause menu.
