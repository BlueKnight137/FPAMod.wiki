# Core concepts
An animation consists of multiple important parts. We will look through these in this page.

## Transformations
Before we can start discussing anything we will introduce the json objects for transformations. These object look like this:
```json
{
   "translation": [0, 0, 0],
   "rotation": [0, -90, 135],
   "scale": [0.68, 0.68, 0.68]
}
```

They consist of:
* `translation`
  * This describes where an item should be on screen using xyz coordinates. (formatted as [x, y, z])
  * It can be omitted and its default value is [0, 0, 0]
* `rotation`
  * This describes how an item should be rotated using the yaw pitch roll rotation system. (formatted as [yaw, pitch, roll])
  * It can be omitted and its default value is [0, 0, 0]
* `scale`
  * This describes how an item should be scaled using xyz coordinates. (formatted as [x, y, z])
  * It can be omitted and its default value is [1, 1, 1]

## Timestamps
This is a real number between 0 and 1 (inclusive). They are used to describe when a keyframe is happening.

Why are the number between 0 and 1? Timestamps are like this because it allows the mod to freely adjust the time length of an animation. For example, the swing speed of items vary from item to item, but we would like the ability to reuse the same animation for multiple items that have different swing speeds. Also the swing speed can change due to potion effects. For example, let's say we have a sword swing animation. If the player gains Haste or Mining Fatigue the swing speed becomes faster or slower. The animation should be able to adjust to this.

# Creating your first animation
## The basics
We will start from a very simple example and slowly add more and more details to it.

Let's say we want to create a new swing animation for diamond shovels. Let that animation be described by the following json object:
```json
{
  "version": "1",
  "initialTransformation": {
    "translation": [0, 0, 0],
    "rotation": [0, -90, 135],
    "scale": [0.68, 0.68, 0.68]
  },
  "keyframes": [
    {
      "transformation": {
        "translation": [0.630625, -0.32, -0.649375],
        "rotation": [0, 110, 0]
      },
      "timestamp": 0
    },
    {
      "transformation": {
        "translation": [0.630625, -0.4, -0.3],
        "rotation": [20, 10, 20]
      },
      "timestamp": 0.5
    },
    {
      "transformation": {
        "translation": [0.630625, -0.32, -0.649375],
        "rotation": [0, 110, 0]
      },
      "timestamp": 1
    }
  ],
  "tweenings": []
}
```

Here's what each field does:
* `version`
  * For now this should be 1, will be used in the future to identify the version of the files if something changes.
* `initialTransformation`
  * Applies a transformation to the item before the animation's transformation begin
  * This is useful for getting your item into a specific orientation that will make it easier to animate (in regards to rotation like yaw, pitch and roll)
  * For this instance we scale down and rotate the item slightly
* `keyframes`
  * Contains the keyframes of the animation.
  * A keyframe needs the following fields:
    * `transformation`
      * Describes how the item should be transformed at the given keyframe.
    * `timestamp`
      * Describes the timestamp of the keyframe.
      * Every animation is timestamped from 0 to 1 so this should be a number between 0 and 1 (inclusive).
      * The order is important, the keyframes should be ordered by timestamp. (the mod could technically handle timestamps out of order but it would make the animation hard to read so we forbid it)
    * Optional: `tag`
      * used to mark keyframes with certain tweenings
      * these will be explained shortly
* `tweenings`
  * used to specify what tweenings should be used for the keyframes
  * we wont dive into it for now

We should also create an appropriate Animation set for this animation. A more in depth look into them can be found [here](https://github.com/BlueKnight137/FPAMod/wiki/Animation-Sets).
```json
{
  "version": "1",
  "items": [
    "minecraft:diamond_shovel"
  ],
  "animations": [
    {
      "type": "fpamod:miss",
      "animation": "your_namespace:example"
    }
  ]
}
```

_Note: `your_namespace` is placeholder for your resourcepack's namespace. You should change this to whatever the namespace of your resourcepack is._

Here is how this animation should look like in game:

![shovel_example_1](https://github.com/user-attachments/assets/427c54cf-8887-48d2-8c3f-d5d2aac6c516)

*TIP: Use F3+T to reload the resourcepack. This way you can reload the animations without having to restart the game.*

## Tweenings
Okay that is cool, but how do I make this look smooth? Simple: we will add tweenings to the animation.
Tweening comes from the word be**tweening** and is a commonly used term in animations to describe the frames between keyframes. Right now our animation uses a static tweening meaning it just jumps from keyframe to keyframe.

Let's change that. Let's say we want a linear animation, meaning each value will change linearly over time.
```json
{
  "version": "1",
  "initialTransformation": {
    "translation": [0, 0, 0],
    "rotation": [0, -90, 135],
    "scale": [0.68, 0.68, 0.68]
  },
  "keyframes": [
    {
      "transformation": {
        "translation": [0.630625, -0.32, -0.649375],
        "rotation": [0, 110, 0]
      },
      "timestamp": 0,
      "tags": [
        "start"
      ]
    },
    {
      "transformation": {
        "translation": [0.5, -0.4, -2],
        "rotation": [20, 10, 20]
      },
      "timestamp": 0.5
    },
    {
      "transformation": {
        "translation": [0.630625, -0.32, -0.649375],
        "rotation": [0, 110, 0]
      },
      "timestamp": 1,
      "tags": [
        "end"
      ]
    }
  ],
  "tweenings": [
    {
      "selectors": [
        "fpamod:full"
      ],
      "tweener": "fpamod:linear",
      "startTag": "start",
      "endTag": "end"
    }
  ]
}
```

Let's dissect what a tweening json object consists of:
* `selectors`
  * Describes what transformation (translation, rotation, scale) should be affected by our tweening.
  * In our case `fpamod:full` will tell the mod to tween over every transformation.
* `tweener`
  * Describes what tweener should be used.
  * In our case `fpamod:linear` will and linear tweening.
* `startTag` and `endTag`
  * Describes what tag should mark the start of the tweening and the end of the tweening.
  * This is what that optional `tags` field in keyframes are for.

The animation should now look like this:

![shovel_example_2](https://github.com/user-attachments/assets/4fcfa7f9-eac8-4a56-a666-d31a7694897b)
