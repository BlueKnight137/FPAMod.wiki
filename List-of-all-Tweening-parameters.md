# List of Tweeners
As a foreword: I won't explain the mathematics of each tweener. You should look them up yourself. But, I will be providing gifs to show the difference between them.
* `fpamod:static`: No intermediate animation between keyframes. This is the default tweening if not specified.
  * ![static_example](https://github.com/user-attachments/assets/f7d833eb-8ba5-4dac-b7e3-c8bfbf16842d)
* `fpamod:linear`: Linear interpolation between keyframes.
  * ![linear_example](https://github.com/user-attachments/assets/2374555f-7f0f-4d77-8fd8-f2848fe25b78)
* `fpamod:quadratic`: Quadratic interpolation between keyframes (aka quadratic [spline](https://en.wikipedia.org/wiki/Spline_(mathematics)))
  * Has an argument which is the starting gradient, or in other words the speed of the animation at the first keyframe. Set it to 0 to start smoothly with no speed.
  * gradient is 0
    * ![quadratic_0_example](https://github.com/user-attachments/assets/2d9b04fa-322d-46db-a471-50bc6ab31b6a)
  * gradient is 1
    * ![quadratic_1_example](https://github.com/user-attachments/assets/98cf51c4-c6ba-44bb-9bd1-3dc33607ac28)
  * gradient is -1
    * ![quadratic_-1_example](https://github.com/user-attachments/assets/8af596a9-9064-4bf9-aab1-95ed31ddf4c2)
* `fpamod:clamped_cubic`: Clamped cubic interpolation between keyframes (aka clamped cubic [spline](https://en.wikipedia.org/wiki/Spline_(mathematics)))
  * Has two arguments which are the starting and ending gradient, or in otherwords the speed of the animation at the first and last keyframe.
  * starting gradient is 0, ending gradient is 0
    * ![clamped_cubic_0_0_example](https://github.com/user-attachments/assets/d628b6c3-f8f2-4e9d-a460-890d1c672ca2)
  * starting gradient is -1, ending gradient is 1
    * ![clamped_cubic_-1_1](https://github.com/user-attachments/assets/b4a8360e-7276-49a1-87e6-19c5fc7ec33c)
* `fpamod:natural_cubic`: Natural cubic interpolation between keyframes (aka natural cubic [spline](https://en.wikipedia.org/wiki/Spline_(mathematics))). The most natural looking interpolation in my opinion (pun not intended). You will be using this a lot.
  * ![natural_cubic_example](https://github.com/user-attachments/assets/f0a3c351-0e54-48eb-a572-17ef771a6f80)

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