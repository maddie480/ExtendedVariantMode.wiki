# Extended Variant Mode tracking page

I received a _lot_ of ideas for Extended Variants. Here is a page gathering everything I got to work with right now. If you want to suggest something, or you found a bug, ping me (max480#4596) on Discord!

This mod currently has **30 variants** + **8 customization options**.

("Fixed/implemented on master" means this is already fixed/working in code, and this will ship in the next GameBanana release.)

## Known Issues

- **Bumpers, puffer fish, etc. refill your dashes even if Don't Refill Dash on Ground is enabled**. They are not supposed to, since it doesn't happen if they are placed in Core. Weird issues happen if I try to modify this behavior though... I'm investigating.
- **Upside Down does not flip UI things upside-down** (like speech bubbles or tutorials). Doing so is not a simple task though.
- **Madeline is extra-squished when Force Duck on Ground is enabled**. Possibly not a bug, but I might look up an explanation for this.

## Enhancement Requests

- **Add UI icons to indicate which variants are enabled**. I can't do art though, so what I did to make up for it is the "Output active variants to file" option. Contributions are welcome if anyone is motivated for it!

## New Variant Requests

### Stuff that should get added soon

Those were picked at random from the "Stuff that might be added" list when I finished version 0.9.0.

- **Extended Game Speed**: like the vanilla variant but with the standard multiplier scale from 0x to 100x. ~~Might or might not include time -1.~~
- **Badeline Bosses Everywhere**: also with customizable attack patterns, because why not.
- **Integrate Super Hot Mod**: I'll check if it is possible or not to randomize Super Hot as if it was a variant. If it is indeed possible, it will be made available to the trigger as well. ~~A little bit by accident.~~

### Stuff that might be added

- **Even more bloom**: Apparently some people didn't get enough bloom. :thinking:
- **Broken Colors**: Just break the game's colors somehow. Much like what came up by accident in the modding community: ![image](https://cdn.discordapp.com/attachments/429775260108324865/623893784937103412/unknown.png)
- **Customize Refills**: make all refills add 2 dashes, or make them only refill dashes or stamina.
- **Springs Everywhere**: Each time Madeline touches a wall, she bounces like if she touched a spring.
- **Always Highest Jump Height**: No matter how long you press the Jump button, you get the max jump height.
- Some fine tuning of gameplay mechanics:
  - Press to Hold Item: Hold jellyfish or Theo by pressing Grab instead of holding it. Release them by pressing Grab again.
  - Prevent Madeline from climbing to the surface if she reaches the top of a wall
  - Prevent Madeline from being pushed up when reaching the top of the water

### Stuff that is unlikely to happen

I'm not very motivated to do those at the moment, but please tell me if you want those to happen.

- **Inverse Gravity** (aka "Flip Level" since this is the same if you combine it with Upside Down): this would be pain incarnate to do. I would have to tell the game to make Madeline walk on the ceiling, jump down, fall up, die if they fall off the screen by the top, etc. Plus, that would make quite a few levels unplayable. Might come out as a helper if I get bored enough to attempt it?
- **Permanent Feather**: force the player to stay in the feather state forever. This might be a little bit too game-breaking though...
- **Inverse Light Sources**: make light sources cast darkness instead. Would only have minimal impact on the game.
- **Click to Teleport**: this doesn't really belong in Extended Variants in my opinion :confused: ~~And this sounds like pain to do.~~
- **Madeline size**: just make her bigger or smaller. Doing this while making sure not to softlock the game in the process could be painful though.
- **Falling Damage**: stun or kill the player if they fall from too high.
- **Modify Music** / **Modify Background**: just replace the music/background with any other you want from the game.
- Input-related Troll Variants: **Kill player if they press 3 directions at once**, **Input lag** and **Mix Controls**... I just feel it's not worth messing with the input code.
- **Spawn Random Stuff**: add random garbage to the level. Not a fan of the idea :thinking:
- **All Strawberries are Moon Berries**: that would have minimal impact on the game, except for free achievement unlocks and spoilers...?