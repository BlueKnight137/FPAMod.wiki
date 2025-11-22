Animation sets are json objects that link animations to certain item actions.

Here's an example of how one of these objects look:
```json
{
    "version": "1",
    "items": [
        "#minecraft:swords"
    ],
    "animations": [
        {
            "type": "fpamod:idle",
            "animation": "your_namespace:animations/sword_idle"
        },
        {
            "type": "fpamod:crit",
            "animation": "your_namespace:animations/sword_crit"
        },
        {
            "type": "fpamod:attack",
            "animation": "your_namespace:animations/sword_attack"
        },
        {
            "type": "fpamod:mine",
            "animation": "your_namespace:animations/sword_mine"
        },
        {
            "type": "fpamod:interact_with_block",
            "animation": "your_namespace:animations/sword_interact_block"
        },
        {
            "type": "fpamod:using_item",
            "animation": "your_namespace:animations/sword_mine"
        },
        {
            "type": "fpamod:miss",
            "animation": "your_namespace:animations/sword_attack"
        },
        {
            "type": "fpamod:equip",
            "animation": "your_namespace:animations/sword_equip"
        },
        {
            "type": "fpamod:unequip",
            "animation": "your_namespace:animations/sword_unequip"
        },
        {
            "type": "fpamod:inspect",
            "animation": "your_namespace:animations/sword_inspect"
        }
    ]
}
```
It consists of the following fields:
* `version`
  * Used to identify what version of animation format it uses.
  * Will be used later to help migrate animation files to new versions of the mod.
* `items`
  * A list specifying what items are affected by this animation set.
  * Can be an item id like `minecraft:diamond_sword` or an item tag identifying multiple items like `#minecraft:swords`
* `animations`
  * A list of json objects that create the link between the action with the item and the animation.
  * These objects have the following fields:
    * `type`: The type of action for which this animation will play.
    * `animation`: The animation that will play.