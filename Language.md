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

These are some very drab colors. Let's add some color to our shapes. The color of a primitive is controlled by the most recent color() used.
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

It's a hot summer's day, so there should be a sun shining down overhead. The below code creates a directional light shining in the direction if (0, -1, 0.4)--note this is not a unit vector, but the program automatically takes care of converting this into one. The light has an intensity of 0.7.

```
directionalLight(0, -1, 0.4, 0.7);
```
<img src="https://github.com/user-attachments/assets/accf67be-92cb-436a-8c6f-2f9d533d41b4" alt="Alt Text" width="400" height="300">

We also have the option to add point lights. This creates a bright yellow point light at position (2, 3, 1). I've also taken the liberty of slightly shifting down our ice cream scoop so it looks a tad more realistic.

```
lightColor(255, 221, 140);
pointLight(2.0, 3.0, 1.0, 0.5);
```
<img src="https://github.com/user-attachments/assets/870070dc-5171-4188-8c8b-359cf1bff787" alt="Alt Text" width="400" height="300">

# Combination Operations
Let's try to make the shape of the ice cream scoop a little more realistic. I'll add a torus near the base of the scoop.

<img src="https://github.com/user-attachments/assets/e6518ee2-1d52-4b09-a2eb-bb6a3c0cc573" alt="Alt Text" width="400" height="300">

The part where the sphere and torus join make them seem a little disjoint, but we can fix this by combining them using a smooth union operator, as follows:

```
smoothUnionBegin();
	sphere(0, 1.6, 2, 1.5);
	torus(0, 0.6, 2, 1.3, 0.5);
smoothUnionEnd();
```
<img src="https://github.com/user-attachments/assets/c1c26af0-bf6f-4b63-b185-fd114ad1c38f" alt="Alt Text" width="400" height="300">

We can adjust the strength of the smooth blending

```
smoothBlendFactor(0.4);
```

<img src="https://github.com/user-attachments/assets/6c51f61d-c440-49c0-ac92-f6e37e9d111b" alt="Alt Text" width="400" height="300">

Real life, like a scoop of ice cream, isn't always perfect. Let's make this scoop look a little more imperfect:

```
smoothBlendFactor(0.45);
smoothUnionBegin();
	sphere(0, 1.6, 2, 1.3);
	sphere(0.8, 1.2, 1.1, 0.6);
	sphere(-0.8, 1.2, 1.2, 0.8);
	torus(0, 0.6, 2, 1.3, 0.5);
smoothUnionEnd();
```

<img src="https://github.com/user-attachments/assets/ead3cf1e-01ee-4d5e-9384-e7d1e05fc9af" alt="Alt Text" width="400" height="300">

What's the point of ice cream if no one's around to enjoy it? Let's take a few bites out of this delicious scoop.

```
smoothBlendFactor(0.3);
smoothSubtractionBegin();
	smoothBlendFactor(0.45);
	smoothUnionBegin();
		sphere(0, 1.6, 2, 1.3);
		sphere(0.8, 1.2, 1.1, 0.6);
		sphere(-0.8, 1.2, 1.2, 0.8);
		torus(0, 0.6, 2, 1.3, 0.5);
	smoothUnionEnd();
	sphere(0.8, 2.8, 1.4, 1.2);
	sphere(0.1, 3.0, 1.6, 0.7);
smoothSubtractionEnd();
```

<img src="https://github.com/user-attachments/assets/2a1864c6-1b0c-4cf9-96b6-fff57921655e" alt="Alt Text" width="400" height="300">

Yum! Although you can nest combination operations to create some really cool and interesting shapes, there are some limitations to using combination operations; namely, all primitives contained within must be the same color. SignSpace does not have support for color interpolation.

# Animation
We have this static ice cream cone, but we can make a slightly more interesting scene by adding animation! Almost every single parameter in SignSpace can be represented by a time-based expression rather than a constant number. This can be done by substituting the keyword `t` in a numerical expression, where `t` is the duration, in seconds, elapsed since the start of the scene. For example, let's try making the ice cream bite bigger over time setting the radius to one of the smoothSubtraction subtrahends to `t`:

```
sphere(0.8, 2.8, 1.4, t);
``` 

<img src="https://github.com/user-attachments/assets/0532fb37-a449-4079-aeb0-33df09d7244a" alt="Alt Text" width="400" height="300">



# Custom Shapes
Users have the ability to define custom shapes. When you construct a custom shape, you want to construct it as if it were centered at the origin. This makes it easier to place multiple copies of it in the future and also allows the best performance of some optimizations. 

Below is the code for the ice cream, updated to be represented as a custom shape. Note that we shifted back all the z-coordinates by 2 units to center the ice cream cone around the origin, and then when we place the cone with the shape() function, we set its transform to (0, 0, 2).

```
	createShapeBegin("ice cream");
		color(255, 199, 245);
		smoothBlendFactor(0.3);
		smoothSubtractionBegin();
			smoothBlendFactor(0.45);
			smoothUnionBegin();
				sphere(0, 1.6, 0, 1.3);
				sphere(0.8, 1.2, -0.9, 0.6);
				sphere(-0.8, 1.2, -0.8, 0.8);
				torus(0, 0.6, 0, 1.3, 0.5);
			smoothUnionEnd();
			sphere(0.8, 2.8, -0.6, 0.4);
			sphere(0.1, 3.0, -0.4, 0.7);
		smoothSubtractionEnd();

		color(171, 127, 89);
		rotateZ(180);
		cone(0, -1.5, 0, 1.0, 2);
	createShapeEnd();

	rotate(0, 0, 0);
	shape("ice cream", 0, 0, 2);
```
Look how easy it is to now paste multiple ice cream cones across our scene. Delicious!

```
	for (int i = 0; i < 4; i++) {
		for (int j = 0; j < 4; j++) {
			rotate(i * 45, j * 30, (i + j) * 10);
			shape("ice cream", -8 + i * 5, -8 + j * 5, 35);
		}
	}
```

<img src="https://github.com/user-attachments/assets/a53eeeb9-9a3b-4877-ac0f-563299dc88f1" alt="Alt Text" width="400" height="300">

