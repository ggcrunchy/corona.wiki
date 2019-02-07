**TODO**: possible additional arguments to `graphics.defineEffect` and their motivation, constraints, etc.

**TODO**: some ways to interact with already-loaded shaders, e.g.

 - replace the source (non-binary shaders)
 - dummy it out ("removing" the shader)
 - updating [uniforms array](https://github.com/ggcrunchy/corona/wiki/Uniform-arrays) if available

Elaborate what all of the above needs to observe. The source-affecting options are mainly throwing a bone to shader editors, so maybe these should be opt-in only... would it make sense to invalidate other options such as category, time dependence, etc.? (I'm thinking any such shader is potentially already making use of the configuration in question, so this would pull the rug out from under it; whereas with the source alone there's less danger.)

---

Rough outline of maximal form:

`kernel = {`
`  -- common stuff`

---

Priority-wise, this is mixed, but I think at the moment everything is related to another idea anyhow.