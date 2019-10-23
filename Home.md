# Extended Variant Mode tracking page

I received a _lot_ of ideas for Extended Variants. Here is a page gathering everything I got to work with right now. If you want to suggest something, or you found a bug, ping me (max480#4596) on Discord!

This mod currently has **27 variants** + **8 customization options**.

("Fixed/implemented on master" means this is already fixed/working in code, and this will ship in the next GameBanana release.)

## Known Issues

- **The Theo Crystals Everywhere variant can be cheated: you could leave the screen holding a jellyfish instead of Theo**. As upward transitions without Theo tend to crash the game, this is quite an issue. _Fixed on master_
- **Enabled variants in the randomizer are not saved on Everest 1070+** (friendly reminder: latest stable is 1067). They reset to everything being enabled after a game restart. Variants enabled via the trigger are also not restored when you save & quit then reload, but this is less of an issue since almost no map uses the trigger anyway :thinking: 
- **Seekers can spawn in seeker barriers**. If they do, they're stuck. It's stupid.
- Reportedly, **Badeline Boosts gives you 2 dashes even if you set Dash Count to less than 2**.
- **Upside Down does not flip UI things upside-down** (like speech bubbles or tutorials). Doing so is not a simple task though.
- **Madeline is extra-squished when Force Duck on Ground is enabled**. Possibly not a bug, but I might look up an explanation for this.

## Enhancement Requests

- **Add UI icons to indicate which variants are enabled**. I can't do art though, so what I did to make up for it is the "Output active variants to file" option. Contributions are welcome if anyone is motivated for it!

## New Variant Requests

### Stuff that should get added soon

- **Make all berries behave like golden ones**: they won't collect until the end of the level, and will send you back to the beginning if you die.
- **Bloom Level**: like Room Lighting except for bloom.
- **Don't Refill Dash on Ground**: much like what happens in Core.

### Stuff that might be added

- **Broken Colors**: Just break the game's colors somehow. Much like what came up by accident in the modding community: ![image](https://cdn.discordapp.com/attachments/429775260108324865/623893784937103412/unknown.png)
- **Customize Refills**: make all refills add 2 dashes, or make them only refill dashes or stamina.
- **Extended Game Speed**: like the vanilla variant but with the standard multiplier scale from 0x to 100x. ~~Might or might not include time -1.~~
- **Badeline Bosses Everywhere**: also with customizable attack patterns, because why not.
- **Integrate Super Hot Mod**: I still don't know if I should just make this a plug-in to the randomizer, or fully integrate the code into Extended Variants, since thefox was OK with that.
- **Springs Everywhere**: Each time Madeline touches a wall, she bounces like if she touched a spring.

### Stuff that is unlikely to happen

I'm not very motivated to do those at the moment, but please tell me if you want those to happen.

- **Inverse Gravity** (aka "Flip Level" since this is the same if you combine it with Upside Down): this would be pain incarnate to do. I would have to tell the game to make Madeline walk on the ceiling, jump down, fall up, die if they fall off the screen by the top, etc. Plus, that would make quite a few levels unplayable. Might come out as a helper if I get bored enough to attempt it?
- **Permanent Feather**: force the player to stay in the feather state forever. This might be a little bit too game-breaking though...
- **Inverse Light Sources**: make light sources cast darkness instead. Would only have minimal impact on the game.
- **Click to Teleport**: this doesn't really belong in Extended Variants in my opinion :confused: ~~And this sounds like pain to do.~~
- **Madeline size**: just make her bigger or smaller. Doing this while making sure not to softlock the game in the process could be painful though.
- **Falling Damage**: stun or kill the player if they fall from too high.
- **Modify Music**: just replace the music with any other you want from the game.
- Input-related Troll Variants: **Kill player if they press 3 directions at once**, **Input lag** and **Mix Controls**... I just feel it's not worth messing with the input code.
- **Spawn Random Stuff**: add random garbage to the level. Not a fan of the idea :thinking: