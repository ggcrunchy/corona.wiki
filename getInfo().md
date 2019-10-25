(What goes in here? For instance, what if it can be sussed out from other info, say in extensions, etc.?)

There are some similar things for discovering how many uniforms are available (both to the vertex and fragment stage; unsure on the [additional possibilities](https://github.com/ggcrunchy/corona/wiki/Geometry-and-compute-kernels)) to use which are germane to [another idea](https://github.com/ggcrunchy/corona/wiki/Uniform-arrays), but of course you need to strip out those used by Corona and that itself could be a slightly variable number according to what gets used. Thus at best this might be an approximation, maybe better served from some of the [kernel extension ideas](https://github.com/ggcrunchy/corona/wiki/Kernel-extensions).

Some of the other proposals might lend themselves to booleans, basically of the `system.getInfo("isSoAndSoSupported")` sort.

This is low- to medium-priority, depending on the value in question.