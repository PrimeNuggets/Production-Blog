---
title: Trinket System (Prefabs)
author: Ibrahim
date: 2026-12-06
---
the trinket abstract class makes the base blueprint for trinkets being used. Then creates the individual trinket classes. The one currently made allows for water regen while not near an oasis. Its regen values change depending on current water level. (will be changed to account for accurate percentages). The trinket's effect is also supposed to have an internal cooldown.

There is also a trinketlist class script, which documents every trinket that will be created. The player script has been adjusted to include trinketlist and call to update existing trinkets, so their effects may occur.

waterlevelpercentscore script was updated to have a separate water regen method for external effects, basically anything that would regen water that isn't an oasis or other world object. This also includes an independent variable for water regen amount for these external effects.

Added a prefab object that the player walks into and picks up, then gets its effect.

<iframe width="1521" height="561" src="https://www.youtube.com/embed/9-cUpletFzQ" title="2026 12 07 22 16 15" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
