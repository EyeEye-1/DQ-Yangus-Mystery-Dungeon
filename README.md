## Dragon Quest: Young Yangus and the Mystery Dungeon English Translation Patch

<div align="center">

<table>
  <tr>
    <td><img src="images/gallery-000.png" width="400"></td>
    <td><img src="images/gallery-001.png" width="400"></td>
    <td><img src="images/gallery-002.png" width="400"></td>
  </tr>
</table>

<table>
  <tr>
    <td><img src="images/gallery-003.png" width="400"></td>
    <td><img src="images/gallery-004.png" width="400"></td>
    <td><img src="images/gallery-005.png" width="400"></td>
  </tr>
</table>

<table>
  <tr>
    <td><img src="images/gallery-006.png" width="400"></td>
    <td><img src="images/gallery-007.png" width="400"></td>
    <td><img src="images/gallery-008.png" width="400"></td>
  </tr>
</table>
</div>

# About this Project
This is a translation patch for the Japanese PS2 game ドラゴンクエスト　少年ヤンガスと不思議のダンジョン (Dragon Quest: Shōnen Yangus to Fushigi no Dungeon)

I have personally gone in and manually typed in every single dialogue box that appears throughout the main story and postgame, while MTL was used as guidance I strictly did not want to just blindly insert it into this sector of the game so that it was handled with care. I made efforts to localize and to give voices to each of the characters so hopefully that shows as you play through the main story and that it feels polished. That being said, examining objects and monster companion dialogue has a lot more MTL without my direct input. While these dialogues are currently a bit more dry and rough for the beta I did ensure that I combed over what they are saying so things like monster synthesis tips should be correct and they aren't mentioning wrong monsters etc. Monster companion dialogue is something I want to tackle a bit later on in the project and frankly, these types of dialogues are completely skippable and most players aren't going to see 90+% of it, a lot of it is like 15k lines or so of different ways of monsters saying simple quips like "I leveled up!" etc.

All of the translated graphics/textures such as the title screens, button prompts, and other various images of text like the loading screens were done by hand from me and created in GIMP. AI was used for python scripts to get the translated dialogue into the game's resource files and to address the bugs below.

Various emulation bugs with PCSX2 have been addressed with this translation patch as well:
- Fixed a cosmetic bug where Yangus would fall through some geometry in a few houses while exiting them.
- Fixed a serious bug in the napping nook of the monster barn where Yangus would fall into a black screen upon entering the 2nd floor and would be unable to interact with the room or the Medal King NPC.
- Fixed a potential blank screen when entering 1F of a dungeon under certain progressed story flags.
- Fixed an NPC animation that would not play correctly upon starting a new game.

This patch also includes a change to increase the amount of characters the file/house/monster companion names can have from 4 (5 for monsters) to 8 for all of them.

Well that's about it for now, the entirety of the game from title screen to postgame credits is in. Beta status will be to compile any bugs that show up for people and to go over the side companion dialogue later on.
