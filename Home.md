# Extended Variant Mode tracking page

I received a _lot_ of ideas for Extended Variants. Here is a page gathering everything I got to work with right now. If you want to suggest something, or you found a bug, ping me (max480#4596) on Discord!

This mod currently has **37 variants** + **15 customization options**.

("Fixed/implemented on master" means this is already fixed/working in code, and this will ship in the next GameBanana release.)

## Known Issues

- **Upside Down does not flip UI things upside-down** (like speech bubbles or tutorials). Doing so is not a simple task though.
- **Madeline is extra-squished when Force Duck on Ground is enabled**. Possibly not a bug, but I might look up an explanation for this.
- **Wind Everywhere doesn't get disabled right away when Extended Variants are disabled**. Added wind only goes away when you die or go to the next screen, so this is not a major issue.
- **Hitting a Badeline boss makes all beams / fireballs from other bosses go away**. That's a vanilla issue, since it was not designed for having multiple bosses at a time.
- **Some new variants are likely to be written in a weird way in the text file** that can be enabled in Randomizer Options. Who uses that anyway...?

## Enhancement Requests

- **Add UI icons to indicate which variants are enabled**. I can't do art though, so what I did to make up for it is the "Output active variants to file" option. Contributions are welcome if anyone is motivated for it!
- **Add more hair colors for 3 to 5 dashes**. Totally like [More Dasheline](https://gamebanana.com/gamefiles/10097) does actually. Except without More Dasheline installed.
- **Add reverse Oshiros everywhere**. DJ Map Helper has reverse Oshiros, so using them should be possible, using DJ Map Helper as an optional dependency.
- **Allow for more dashes**. Up to 10 maybe?
- **Add an option to disable Badeline bosses slowdown effects**. Much like the Seeker and Oshiro slowdown options.
- **Rearrange the Mod Options menu**. Separate it into multiple screens, make them in their own subscreen, or something.
- **Add an option to turn on or off all variants in the randomizer options**.

## New Variant Requests

### Ideas list (in no particular order)

- **Explode Launch Speed**: put a multiplier on the speed bumpers / puffer fish / respawning seekers give you. Might come with an option to **disable or force the speed boost** you get by holding away from them. 
- **Death Limit**: if you die too much on a level, you'll have to start over! Kinda like golden berries but a bit more forgiving I guess.
- **Visual Effects**: add more stuff than color grades (glitch/anxiety effects and so on?)
- **Customize Refills**: customize the number of dashes they give (separately for 1- and 2-dash refills), and (maybe) make them only refill dashes or stamina.
- **Always Highest Jump Height**: No matter how long you press the Jump button, you get the max jump height.
- **Springs Everywhere**: Each time Madeline touches a wall, she bounces like if she touched a spring.
- **Steam Walls Everywhere**: if you got [Factory Helper](https://gamebanana.com/gamefiles/10260) at hand, spawn steam walls from it everywhere. (May be cancelled if this turns out to break too many rooms.)
- **Rising Lava / Falling Ice Everywhere**: if I could find some way to make that not too game-breaking, that sounds kinda cool actually!
- **Permanent Feather**: force the player to stay in the feather state forever. And find a way to keep the game playable. :thinking: 
- **Refill Dash on Grab**
- **More stuff around invisibility**: being invisible at all times, stop emitting a light source, or even make the level invisible...?
- **Permanent Jellyfish**: Always have Madeline holding a jellyfish.
- **Noclip**: When using Everything is Underwater, also allow Madeline to go through walls.
- **Disable momentum when jumping from a moving platform**, as a troll variant.
- Some fine tuning of gameplay mechanics:
  - Press to Hold Item: Hold jellyfish or Theo by pressing Grab instead of holding it. Release them by pressing Grab again.
  - Prevent Madeline from climbing to the surface if she reaches the top of a wall
  - Prevent Madeline from being pushed up when reaching the top of the water
  - Tweak the delay on the ground before a strawberry is collected
- **Multiple Madelines**: Putting that there because I'm curious of how the game would handle this.
- **Protection Shield**: Allow Madeline to take one hit before killing her (kinda like Mario after taking a mushroom).

### Stuff that is unlikely to happen

I'm not very motivated to do those at the moment, but please tell me if you want those to happen.

- **Trigger Spikes Everywhere**: I put that here because trigger spikes are entities I would have to cover all FG tiles with. Sounds bad. :confused: 
- **Inverse Gravity** (aka "Flip Level" since this is the same if you combine it with Upside Down): this would be pain incarnate to do. I would have to tell the game to make Madeline walk on the ceiling, jump down, fall up, die if they fall off the screen by the top, etc. Plus, that would make quite a few levels unplayable. Might come out as a helper if I get bored enough to attempt it?
- **Inverse Light Sources**: make light sources cast darkness instead. Would only have minimal impact on the game.
- **Click to Teleport**: this doesn't really belong in Extended Variants in my opinion :confused: ~~And this sounds like pain to do.~~
- **Madeline size**: just make her bigger or smaller. Doing this while making sure not to softlock the game in the process could be painful though.
- **Falling Damage**: stun or kill the player if they fall from too high.
- **Modify Music** / **Modify Background**: just replace the music/background with any other you want from the game. For the music, the Jukebox from [Vanilla Tweaks](https://gamebanana.com/gamefiles/10301) should have you covered.
- Input-related Troll Variants: **Kill player if they press 3 directions at once**, **Input lag** and **Mix Controls**... I just feel it's not worth messing with the input code.
- **Spawn Random Stuff**: add random garbage to the level. Not a fan of the idea :thinking:
- **All Strawberries are Moon Berries**: that would have minimal impact on the game, except for free achievement unlocks and spoilers...?
- **time -1**: it's definitely fun, but definitely too game-breaking.
- **Integrate Super Hot Mod**: since Super Hot Mod now has a toggle, you can just grab it independently [on GameBanana](https://gamebanana.com/gamefiles/7936). The interest of integrating it into Extended Variants seems pretty limited (except if you want it randomized maybe). If you think otherwise, tell me!
- **Pause Speedrun Timer on Pause Menu**: this doesn't fit in Extended Variants.
- **Play as Seeker**: it sounds like it would be a lot of work to make that actually fun. In vanilla, the player seeker can only dash around and go kill Madeline. Everything else would need more coding. :thinking: 