# Programming Challenge
## Goal
Try to take the code from the  branch and change it so that it works with angle values! Your goal will be to write a program that instructs the robot to do the following:
* Move forward, backward, and side-to-side based on the left stick, and rotate based on the right stick.
    * This is the same as the code that is already written.
* Move (not rotate) at a 30° angle while pressing *a*, at a 60° angle while pressing *b*, a 150° angle while pressing *x*, and a 120° angle while pressing *y*.
    * For "bonus points", add some button (perhaps a trigger) that, while being held, would make the robot move in the opposite direction that it normally would.

## Relevant Resources:
* [Helpful resource](https://seamonsters-2605.github.io/archive/mecanum/) for visualizing the mecanum drivetrain, and the math to convert angles into wheel power levels.
* A brief overview of the [[Code Organization Scheme]]
* Relevant math functions and variables
   * `Math.PI` returns π
   * `Math.abs(double a)` returns the absolute value of a
   * `Math.sin(double a)` returns the sine of a (radians)
   * `Math.cos(double a)` returns the cosine of a (radians)
   * `Math.tan(double a)` returns the tangent of a (radians)
   * `Math.toDegrees(double angRad)` returns the degree measurement of angRad radians
   * `Math.toRadians(double angDeg)` returns the radidan measurement of angDeg degrees
   * That should more than cover any unusual math operations you may need to use, but if you need something else you can probably find it looking [here](https://docs.oracle.com/javase/7/docs/api/java/lang/Math.html)
## Buttons
For this challenge, you will need to know how to use buttons on the gamepad. The following is a simple code snippet that shows an example of how you might use a button.
```java
if(gamepad1.a){ // In English: "If a is pressed do..."
    //".... whatever code should run while a is pressed"
}
