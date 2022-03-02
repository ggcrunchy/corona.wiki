**TODO**: This would be a refinement of the idea I proposed on the feedback page, [here](http://feedback.coronalabs.com/forums/188732-corona-feature-requests-feedback/suggestions/7608987-display-object-instancing) and [here](http://feedback.coronalabs.com/forums/188732-corona-feature-requests-feedback/suggestions/7609740-display-object-instancing-part-2-adding-data). It's not terribly useful without [uniform arrays](https://github.com/ggcrunchy/corona/wiki/Uniform-arrays) and seems like it would be most naturally implemented on top of [custom display objects](https://github.com/ggcrunchy/corona/wiki/Custom-display-object) (although I'm not sure if those ideas are there, yet), so this should mature a bit until those are more realized.

This is designed around drawing an instanced primitive, perhaps just a shape or image depending on complexity. Ideally this would be provided by the hardware, but since it can be emulated well enough, allowing for that as well. It might make sense to require some of this be [spelled out in the kernel](https://github.com/ggcrunchy/corona/wiki/Kernel-extensions), just to hash out inconsistencies?

As mentioned in the proposal, a number of approaches fall out of the ability to instance things: lists of N items, but also M lists _with_ N items, i.e. multiple data frequencies. Simple iteration sans data is possible as well, though likely to be rare. The data might well outnumber the uniforms capacity, so would be fed in gradually. Depending on what was wanted, different ways are available to schedule the operation, namely an explicit count or deduced from data length.

(For instance, see OpenGL's [instanced arrays](https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_instanced_arrays.txt) extension.)

The divisor API actually tends to be used _instead_ of uniforms, simply dedicating channels to the data. This might be a useful extension down the road.

Would it actually rely on properties as per the proposal, say using "display object extensions" (which seem to be limited to physics at the moment)? We need at least a count (or multiple, in some modes), optionally with a data payload. This approach seems easy enough to use. Alternatively, we would have a companion custom display object that can be paired to the object we want to instance, then set count et al. via methods. But this latter approach makes lifetimes and the usage pattern a little weird, unless our auxiliary object were something like a one-child-at-most group.

---

Following up on a quandary in the proposal, it looks like for vertex userdata-based shaders we could use the **z** texture coordinates to hold the index, although this rather awkwardly removes the ability to also do vertex deformation (at least, I think this is what **z** does).

Having looked into it, I think doing this properly would expand upon the "program mods", with the attributes and accompanying code adjusted a bit. There would also be some sort of prologue and epilogue commands emitted into the buffer that would basically rewind (during software instancing) to update the index and loop on the geometry. This would be maintained through some data structure also shared by the draw commands, perhaps, and in theory could coalesce identical instanced geometries, perhaps upgrading them from software to hardware if a threshold were crossed, though that would be an optimization.

In any case, some sort of `CoronaInstanceIndex` or similar would be `#define`'d into the vertex kernel's header.

For **default** geometry, the texture's **z** ought to work; if we want an **instanced25D** mod, the position's **z** is available, although the attribute needs to be 3-component (thus might not be appropriate to just spruce up **25D**). The index macro would be `#define`d as `a_TexCoord.z` or `a_Position.z`, respectively.

On Slack it was mentioned that composites with two image sheets is a problem. This would probably call for a mod as well, maybe with the uv spread into both **z**s? The instanced variant would take whatever was decided as a point of departure, of course.

Indexed meshes (and maybe other things?) present a complication in already being on the GPU, so stuffing the index into the vertex is a non-starter. However, since these are also not batched, we could use a uniform component. In fact, it looks as though, when considered as a soup of `vec4`s, there might be some unused space anyway. We could pack a few together and alter the corresponding `#define`s to smooth it away. Anyhow, this would entail an **instancedIndexMesh** or **instancedOnGPU** mod. The index macro would be, say, `u_Floats.z`.

If hardware instancing is available, there would be variants for each of the above. The attributes would remain as the default. The index macro would be whatever the platform provides, e.g. `gl_InstanceId`.

3D would probably just add a variant for all the foregoing, though **25D** presents an interesting case. In "default", we might just add another **w** component to one attribute and put the index there, or simply introduce a one-component index attribute.

---

This is medium-priority and in any case should wait on other progress.

**UPDATE**: In [this plugin](https://github.com/ggcrunchy/solar2d-plugins/tree/master/engine_testing/custom-objects-test3) and a couple of its samples, based on ["custom objects" #3](https://github.com/coronalabs/corona/pulls), the software version of instancing is demonstrated. This follows some of the ideas above.

Hardware instancing is also available in [this WIP](WIPs), at least on Mac. This will be a bit spotty, since extension support must be queried for this feature.