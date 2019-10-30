# Extended Variant Mode tracking page

I received a _lot_ of ideas for Extended Variants. Here is a page gathering everything I got to work with right now. If you want to suggest something, or you found a bug, ping me (max480#4596) on Discord!

This mod currently has **27 variants** + **8 customization options**.

("Fixed/implemented on master" means this is already fixed/working in code, and this will ship in the next GameBanana release.)

## Known Issues

- **Upside Down does not flip UI things upside-down** (like speech bubbles or tutorials). Doing so is not a simple task though.
- **Madeline is extra-squished when Force Duck on Ground is enabled**. Possibly not a bug, but I might look up an explanation for this.

## Enhancement Requests

- **Add UI icons to indicate which variants are enabled**. I can't do art though, so what I did to make up for it is the "Output active variants to file" option. Contributions are welcome if anyone is motivated for it!
- **Unhook all methods when Extended Variants is completely disabled**. This would be way more cleaner, as there would not be hooks that do nothing scattered all around Celeste. This also implies hooking all methods automatically again if playing a level using the Extended Variants Trigger. _Done on master_

## New Variant Requests

### Stuff that should get added soon

- **All Strawberries are Goldens**: they won't collect until the end of the level, and will send you back to the **first strawberry you collected** if you die. They will still look like normal berries. _Implemented on master_
- **Bloom Level**: like Room Lighting except for bloom. _Implemented on master_
- **Don't Refill Dash on Ground**: does pretty much the same thing as what happens in Core, also affects things like dashing out of a dream block. _Implemented on master_

**All of this has been implemented: Release coming soon!**

### Stuff that might be added

- **Broken Colors**: Just break the game's colors somehow. Much like what came up by accident in the modding community: ![image](https://cdn.discordapp.com/attachments/429775260108324865/623893784937103412/unknown.png)
- **Customize Refills**: make all refills add 2 dashes, or make them only refill dashes or stamina.
- **Extended Game Speed**: like the vanilla variant but with the standard multiplier scale from 0x to 100x. ~~Might or might not include time -1.~~
- **Badeline Bosses Everywhere**: also with customizable attack patterns, because why not.
- **Integrate Super Hot Mod**: I still don't know if I should just make this a plug-in to the randomizer, or fully integrate the code into Extended Variants, since thefox was OK with that.
- **Springs Everywhere**: Each time Madeline touches a wall, she bounces like if she touched a spring.
- **Always Highest Jump Height**: No matter how long you press the Jump button, you get the max jump height.
- **Press to Hold Item**: Hold jellyfish or Theo by pressing Grab instead of holding it. Release them by pressing Grab again.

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