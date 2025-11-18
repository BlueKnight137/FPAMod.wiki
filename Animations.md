This is how a very simple animation file looks like:
```json
{
  "version": "1",
  "initialTransformation": {
   "translation": [0, 0, 0],
    "rotation": [0, -90, 135],
    "scale": [0.68, 0.68, 0.68]
  },
  "keyFrames": [
    {
      "transformation": {
        "translation": [0.630625, -0.32, -0.649375],
        "rotation": [0, 110, 0]
      },
      "timeStamp": 0
    },
    {
      "transformation": {
        "translation": [0.630625, -0.4, -0.3],
        "rotation": [20, 10, 20]
      },
      "timeStamp": 0.5
    },
    {
      "transformation": {
        "translation": [0.630625, -0.32, -0.649375],
        "rotation": [0, 110, 0]
      },
      "timeStamp": 1
    }
  ],
  "tweenings": []
}
```

Here's what each field does:
* `version`
  * for now this should be 1, will be used in the future to identify the version of the files if something changes
* `initialTransformation`
  * applies a transformation to the item before the animation's transformation begin
  * this is useful for getting your item into a specific orientation that will make it easier to animate
  * for this instance we scale down and rotate the item slightly
* `keyFrames`
  * contains the keyframes of the animation
  * a keyframe needs the following fields:
    * `transformation`
      * describes how the item should be transformed at the given keyframe
    * `timestamp`
      * describes the timestamp of the keyframe
      * every animation is timestamped from 0 to 1 so this should be a number between 0 and 1 (inclusive)
      * the order is important, the keyframes should be ordered by timestamp
    * Optional: `tag`
      * used to mark keyframes with certain tweenings
      * these will be explained shortly
* `tweenings`
  * used to specify what tweenings should be used for the keyframes
  * we wont dive into it for now