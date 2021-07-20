1) Using uniforms (more specifically our previously defined u_MVP):
Using this approach, we call our draw function several times.
Advantage: We don't have to create a new vertex buffer object/ add data to our vertex buffer object.
Disadvantage: This can be slow, as uniforms transfer data from the CPU to the GPU, and so we don't want to use this solution for a lot of objects.
With this approach, you use setuniform4f (or whatever you called your function) to pass a u_MVP matrix (which has been pre-calculated on our side, i.e. the CPU side). For each object, you translate the model matrix a bit differently to move the model into a different area.

2) Batching.
Only need to call draw function once.
Advantage: If all the data is sent at once, there'll only be one transfer and so it won't slow down as it goes through the objects.
Disadvantage: Requires us sending and storing more data to the GPU, taking up more VRAM.
With this approach, when making the data that will be copied into your VBO, make sure you plot all vertex positions, and draw as you would normally.