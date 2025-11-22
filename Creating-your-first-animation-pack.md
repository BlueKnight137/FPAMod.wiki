Animation packs are resource packs.
Before beginning I recommend becoming familiar with the very basics of [creating resource packs](https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack).

Once an empty resource pack has been created it should be simple to add animations.

There are two core resources related to animations: _**Animations**_ and _**animation sets**_

_**[Animations](https://github.com/BlueKnight137/FPAMod/wiki/Animations)**_ are objects describing how an item should be moved on the screen. It has no knowledge of what that item is (which is good for reusability). They reside under `assets/<your_namespace>/fpamod_animations`.

[_**Animation sets**_](https://github.com/BlueKnight137/FPAMod/wiki/Animation-Sets) are objects that link animations to the certain actions of items. For example it could describe what animation should be played when the player swings a diamond sword. They should be under `assets/<your_namespace>/fpamod_animation_sets`.

These will be your two main files for creating animations.