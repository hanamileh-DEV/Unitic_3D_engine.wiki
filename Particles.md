This engine has support for particles, which can be as simple geometric shapes (like a circle or a square) so and have a sprite texture. To create particles, use the function:
`unitic.addparticle(x, y, z, vx, vy, vz, ax, ay, az, color_or_uv, size, lifetime)`
* x, y, z is the initial position of the particle
* vx, vy, vz - Particle velocity (velocity is added to coordinates each frame)
* ax, ay, az - Particle acceleration (acceleration is added to velocity each frame) Can be used to create the effect of wind or gravity
* color_or_uv - If an int value is entered, the particle uses it as a color and draws a shape, otherwise if the table {{x1,y1},{x2,y2},bg_color} is entered, the particle uses it as uv coordinates, where x1,y1 is the upper left corner, x2, y2 is the lower right corner, bg_color - background color
* size - If an int/float value is entered, it is used as the particle size, otherwise if the {height,width} table is entered, it is used as the width and height of the particle
* lifetime - The lifetime of the particle in ticks (1/60 of a second) after which the particle disappears

Using this function, you can easily embellish the environment by creating fire and smoke from a campfire, waves and water particles from the nearest river, the effect of falling leaves from a tree, and so on.
Note that the display and shape of the particles can be configured in the **unitic** table.