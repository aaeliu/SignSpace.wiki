# Primitives

## Shapes

Let's start by adding some basic primitives to our scene. First, we'll define the background color of our scene. We'll choose a nice, summery sky blue for this demo. We can define the background color using the `background()` function, as follows:

```
background(199, 232, 255);
```
<img src="https://github.com/user-attachments/assets/739e9543-ed06-443b-89d8-0993a2e90c28" alt="Alt Text" width="400" height="300">

Now, let's start adding our primitives. SignSpace has several primitives available: `sphere()`, `box()`, `cone()`, `cylinder()`, and `torus()`. Let's add a sphere and a cone to our scene. 

```
sphere(0, 2, 2, 1.5);
cone(0, -1.5, 2, 1.0, 2);
```
This creates a sphere centered at (0, 2, 2) with a radius of 1.5, and a cone centered at (0, -1.5, 2) with a radius of 1.0 and half-height of 2.

<img src="https://github.com/user-attachments/assets/d49c74b8-4bd0-4646-979e-2ce47e000e07" alt="Alt Text" width="400" height="300">

These are some very drab colors. Let's add some color to our shapes.
```
color(255, 199, 245);
sphere(0, 2, 2, 1.5);

color(171, 127, 89);
cone(0, -1.5, 2, 1.0, 2);
```
<img src="https://github.com/user-attachments/assets/ac9fa804-c977-47d3-9f36-76df9c37b1bf" alt="Alt Text" width="400" height="300">

This sort of reminds me of a strawberry ice cream cone--but the cone is upside down! We can fix this by rotating the cone 180 degrees about the Z-axis.

```
color(171, 127, 89);
rotateZ(180);
cone(0, -1.5, 2, 1.0, 2);
```

<img src="https://github.com/user-attachments/assets/dcd862f5-bdfd-4956-beea-c00764e68dc2" alt="Alt Text" width="400" height="300">

Yum! We're starting to get somewhere. You'll notice that the colors are still pretty dark--this is because we have no lighting in the scene. We'll fix this in the next section.

## Light

# Colors

# Combination Operations

# Animation

# Custom Shapes

