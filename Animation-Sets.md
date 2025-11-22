# Basic example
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
            "animation": "your_namespace:sword_idle"
        },
        {
            "type": "fpamod:crit",
            "animation": "your_namespace:sword_crit"
        },
        {
            "type": "fpamod:attack",
            "animation": "your_namespace:sword_attack"
        },
        {
            "type": "fpamod:mine",
            "animation": "your_namespace:sword_mine"
        },
        {
            "type": "fpamod:interact_with_block",
            "animation": "your_namespace:sword_interact_block"
        },
        {
            "type": "fpamod:using_item",
            "animation": "your_namespace:sword_mine"
        },
        {
            "type": "fpamod:miss",
            "animation": "your_namespace:sword_attack"
        },
        {
            "type": "fpamod:equip",
            "animation": "your_namespace:sword_equip"
        },
        {
            "type": "fpamod:unequip",
            "animation": "your_namespace:sword_unequip"
        },
        {
            "type": "fpamod:inspect",
            "animation": "your_namespace:sword_inspect"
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

# List of animation types
* `fpamod:idle`: Played when the player is not doing anything.
* `fpamod:attack`: Played when the player is attacking an entity.
* `fpamod:crit`: Played when the player is attacking an entity and is dealing critical damage.
* `fpamod:mine`: Played when the player is mining a block.
* `fpamod:interact_with_block`: Played when the player is interacting with a block (opening chests, flicking levers etc...)
* `fpamod:using_item`: Played when the player is using the item (eating food, throwing snowball etc...)
* `fpamod:miss`: Played when the player is swinging the item without it mining a block or attacking an entity.
* `fpamod:equip`: Played when the player is equiping the item.
* `fpamod:unequip`: Played when the player is unequiping an item.
* `fpamod:inspect`: Played when the player is inspecting the item.