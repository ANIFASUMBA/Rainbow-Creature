# Procedural Rainbow Creature

An interactive HTML5 Canvas animation featuring a 90-segment tapered spine, inverse kinematics (IK) legs, glowing rainbow hues, and cursor/touch steering.

## Features

* **Procedural Spine & Steering:** A 90-segment body that follows the head smoothly, steering toward your mouse or touch position and falling back to an automatic figure-eight patrol pattern when idle.
* **Inverse Kinematics (IK) Legs:** Paired articulated legs attached along the spine that step forward with a smooth lift arc when stretched past their reach threshold.
* **Rainbow Trail & Glow:** Dynamic `hsl()` color shifting across every segment over time with subtle glow and semi-transparent motion trails.
* **Responsive Canvas:** Automatically resizes to match the browser viewport.

## How to Run

1. Save the code as `index.html`.
2. Open `index.html` in any modern web browser (or launch it with VS Code's **Live Server**).
3. Move your mouse or drag on a touch screen to guide the creature.

## Customization

Inside `index.html`, you can easily experiment with the behavior and appearance:

* **Body length & leg count:** Adjust `count` (currently `90`) and the `legIndices` loop step inside `createCreature()`.
* **Speed & turning:** Tune `steerTo` smoothing (`0.16`), movement speed (`18`), or `segment.follow()` spacing.
* **Colors & trail fade:** Change the `hsl(...)` formula in `Creature.update()` or the trail opacity (`rgba(0, 0, 0, 0.35)`) in `loop()`.

## Built With

* HTML5
* CSS3
* Vanilla JavaScript (HTML5 Canvas 2D API)
