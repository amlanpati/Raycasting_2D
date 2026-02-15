# Physics for Creative Coders: Video 4 – Raycasting & Vision 🔦

Welcome to the fourth project in the “Foundations of Game Engines” series!
In this installment, we move from movement and soft bodies into visual perception—building a system that determines what a player can see inside a 2D world.

This project demonstrates how to calculate real-time vision and shadow boundaries using nothing but geometry and JavaScript.

## 📁 Repository Structure

simple_raycasting.html: A basic ray that projects toward the mouse and stops at the first wall intersection.

advanced_raycasting.html: An optimized version that casts rays only toward wall corners for sharper and faster shadows.

interactive_raycasting.html: A version that allows the users to understand raycasting by toggling between a few stages of raycasting.

## 🧠 Key Concepts

Raycasting: A technique where a ray is projected into the scene to detect collisions with obstacles.

Parametric Line Intersection: Each ray and wall segment is represented using parametric equations:

t → distance along the ray
u → position along the wall segment

A valid intersection occurs when:
0 ≤ t ≤ 1
0 ≤ u ≤ 1

This ensures the collision happens within the visible parts of both segments.

Closest Hit Detection: The ray checks all walls and selects the nearest intersection point to simulate realistic shadow blocking.

## 🚀 The "Amlan Challenges" (Level Up!)

### Level: Beginner

- The Flashlight Cone: Instead of a single ray, create a small fan of rays at a 45-degree arc to simulate a flashlight beam.

- Colored Walls: Give each wall a different color and tint the ray when it hits.

- The Hit Marker: Change the color of the hit point (red dot) based on the distance from the source.

### Level: Intermediate

- Full 360° Vision: Cast rays in all directions and form a visibility polygon.

- Rotating Obstacles: Make one wall rotate around a pivot point. How does the shadow change?

- Distance Fade: Make the rays get dimmer (lower opacity) as they get further from the source.

### Level: Advanced

- Soft Shadows: Cast multiple rays near each vertex to create smoother shadow edges.

- Dynamic Level Generator: Randomly generate walls each time the page loads.

- Multi-Light System: Add two or more light sources. How do their visibility regions combine?

## 📺 Watch the Tutorial

[\[YouTube Video\]](https://youtu.be/mG6Y4183qhI)

If this project helped you understand raycasting, feel free to ⭐ the repo!

## 🔬 Try out the Labs

[\[Website\]](https://amlanpati.co.in/labs/raycasting/)

Experiment with raycasting by tweaking light mode, glow radius and wall count in real time.

## Connect with me:
[LinkedIn](https://www.linkedin.com/in/amlan-pati/) | [Instagram](https://www.instagram.com/theAmlanPati/) | [Twitter](https://x.com/TheAmlanPati)