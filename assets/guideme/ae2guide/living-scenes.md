---
navigation:
  title: Living scenes
  icon: minecraft:campfire
  position: 1
---

# Living scenes

Scenes run on their own clock, so fire burns, smoke rises and machines run as they do in the world. This furnace lights up while coal flies into it, and a cow stands by. <BlockAnnotation pos="1 0 0" color="#ffd040">The furnace</BlockAnnotation> marks are kept too.

<GameScene zoom="4">
  <Block id="minecraft:grass_block" x="0" y="0" z="0" />
  <Block id="minecraft:grass_block" x="1" y="0" z="0" />
  <Block id="minecraft:grass_block" x="2" y="0" z="0" />
  <Block id="minecraft:grass_block" x="0" y="0" z="1" />
  <Block id="minecraft:grass_block" x="1" y="0" z="1" />
  <Block id="minecraft:grass_block" x="2" y="0" z="1" />
  <Block id="minecraft:furnace[facing=south,lit=false]" x="1" y="1" z="0" />
  <Block id="minecraft:campfire[lit=true]" x="2" y="1" z="0" />
  <Entity id="minecraft:cow" x="0.5" y="1" z="1.5" rotationY="200" />
  <BlockAnnotation pos="1 1 0" color="#ffd040">The furnace: lit from tick 20 to 60 of each 80.</BlockAnnotation>
  <Animation period="80">
    <MovingItem item="minecraft:coal" from="1.5 2.6 1.6" to="1.5 1.6 0.6" ticks="0 20" />
    <At x="1" y="1" z="0" ticks="20 60" id="minecraft:furnace[facing=south,lit=true]" />
  </Animation>
</GameScene>

Your jump key is <KeyBind id="key.jump" />, <PlayerName />. <CommandLink command="/time set day">Click here to make it day</CommandLink> (as if typed in chat).
