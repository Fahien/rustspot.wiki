To render a field of grass we use a custom shader by taking advantage of [Worley noise](https://en.wikipedia.org/wiki/Worley_noise), commonly used to simulate biological events, such as the wind in our case. We also use a [unit triangle](https://reference.wolfram.com/language/ref/UnitTriangle.html) mesh for the blade of grass, and a simple quad for the ground plane.

The color of the grass is [#1F6420](https://www.color-name.com/dark-grass.color), but the top of the blades should be brighter. Considering that the top vertex of our unit triangle is the only one with a non-zero Y coordinate, we can easily make it brighter without using conditional branches by adding the current Y position to the RGB color channels in the vertex shader. This value will affect the ambient component in the subsequent fragment shader.
```c
float top_color_weight = 2.0;
color.rgb += vec3(top_color_weight * in_pos.y);
```

Just one blade of grass is not enough, we would like many, therefore we render them with a technique called [instancing](https://learnopengl.com/Advanced-OpenGL/Instancing). With this, every instance will have a different ID, accessible from vertex shader by the global variable `gl_instanceID`. With this variable we move each blade in a different spot, very much like a grid, so the final touch would be to just randomize the position of the blade within its own _cell_.

Now, with the Worley noise function we can calculate our _wind value_. Of course it should depend on both the position of the single blade and time. Considering that the wind should affect the shape of the blades, a good strategy is to apply a transformation to the top of the blade depending on the wind direction and the value just calculated, which means a simple rotation by an axis and an angle.

[[image/grass.gif]]
