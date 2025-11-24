# List of Tweeners
As a foreword: I won't explain the mathematics of each tweener. You should look them up yourself. But, I will be providing gifs to show the difference between them.
* `fpamod:static`: No intermediate animation between keyframes.
* `fpamod:linear`: Linear interpolation between keyframes.
* `fpamod:quadratic`: Quadratic interpolation between keyframes (aka quadratic [spline](https://en.wikipedia.org/wiki/Spline_(mathematics)))
  * Has an argument which is the starting gradient, or in other words the speed of the animation at the first keyframe. Set it to 0 to start smoothly with no speed.
* `fpamod:clamped_cubic`: Cubic interpolation between keyframes (aka clamped cubic [spline](https://en.wikipedia.org/wiki/Spline_(mathematics)))
  * Has two arguments which are the starting and ending gradient, or in otherwords the speed of the animation at the first and last keyframe.
* `fpamod:natural_cubic`: Cubic interpolation between keyframes (aka natural cubic [spline](https://en.wikipedia.org/wiki/Spline_(mathematics)))

# List of Tweening selectors
* `fpamod:full`: Does tweening on all the transformation parameters of the keyframes.
* `fpamod:translation`: Does tweening on only the translation parameters of the keyframes.
* `fpamod:rotation`: Does tweening on only the rotation parameters of the keyframes.
* `fpamod:scale`: Does tweening on only the scale parameters of the keyframes.
* `fpamod:x`: Does tweening on only the x translation parameter of the keyframes.
* `fpamod:y`: Does tweening on only the y translation parameter of the keyframes.
* `fpamod:z`: Does tweening on only the z translation parameter of the keyframes.
* `fpamod:yaw`: Does tweening on only the yaw (first) rotation parameter of the keyframes.
* `fpamod:pitch`: Does tweening on only the pitch (second) rotation parameter of the keyframes.
* `fpamod:roll`: Does tweening on only the roll (third) rotation parameter of the keyframes.
* `fpamod:scale_x`: Does tweening on only the x scale parameter of the keyframes.
* `fpamod:scale_y`: Does tweening on only the y scale parameter of the keyframes.
* `fpamod:scale_z`: Does tweening on only the z scale parameter of the keyframes.