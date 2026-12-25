# Crops Drop XP!
_**Gain The Wisdom of Plants!™**_

Make all crops drop **1 XP Point** each. <sub>(As it always should have been.)</sub>

<sub>Note: <b>1 XP Point</b>, not level. that would be busted.</sub>

<iframe width="560" height="315" src="https://www.youtube.com/embed/_bcsXKN9CIE?si=jAhCmmUogYYjoJhf" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---

Crops that drop XP:
- Wheat
- Carrots
- Potatoes
- Beetroots
- Chorus

Crops that don't:
- Pumpkin
- Melon
- Torchflower
- Pitcher thing

---

I had to leave out pumpkins and melons to avoid an infinite xp loop.

As for the flowers... Well they're flowers, not really crops. I may think about adding them at some point. <sub>Though I don't think anyone even grows them tbh</sub>

---

No AI used. (obviously)

By [**Otterboing** <img width="32" src="https://avatars.githubusercontent.com/u/262033993?v=4" alt="User Icon">](https://github.com/otterboing)

[GitHub Page](https://github.com/otterboing/Crops-Drop-XP-Datapack)

MIT Licence

## Technical

The current method I'm using to do this goes as follows:

1. Add an entry into the crop's loot table that drops a `test_block` with the item name `636919-673734-1046526` "Random number idk"
2. Make a function file that executes as any item that is a test_block with that name, to summon an xp orb then... "delete it self".
3. Clear the named test_blocks from all players in survival in case you somehow pick one up.

#### Problems

Given how this is currently done, you may see a test_block or two pop up randomly for a frame, this won't effect gameplay, just might be annoying.

If you find this un-accepable you can message me or something and I'll make a resource pack that makes test_blocks invisible.

#### Preformance
It's pretty bad lol.

It's not that noticable, but for what it's trying to do it should not be dropping any frames like it is. <sub>(Maybe my computers just bad though)</sub>