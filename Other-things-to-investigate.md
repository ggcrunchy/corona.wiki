Just some notes about where I'm looking, that seem interesting even though I have fuzzy ideas at best.

First off, looking into meshes. I have some ideas that _might_ benefit from index reassignment, but maybe it wouldn't amount to anything. I've also come across some interesting "cache optimization" papers and repos but don't even know if these are relevant to Corona's approach. If [compute kernels](https://github.com/ggcrunchy/corona/wiki/Geometry-and-compute-kernels) became a thing, however, there might be genuine opportunities here. Also curious where [vertex formats](https://github.com/ggcrunchy/corona/wiki/Vertex-formats) might fit.

Skimming the hit test logic as well as that for fonts. The former is relevant to [custom display objects](https://github.com/ggcrunchy/corona/wiki/Custom-display-object), but of course ["manual touch"](http://feedback.coronalabs.com/forums/188732-corona-feature-requests-feedback/suggestions/32583772-a-manual-simulatetouch-event) is probably handled somewhere in here.

Also looking at text and where some sort of [advanced text support](http://feedback.coronalabs.com/forums/188732-corona-feature-requests-feedback/suggestions/4784694-display-newtext-advanced-options-justification) might fit in. I sort of see where the logic lies, although obviously it has implications such as the aforementioned hit testing. Both myself and others have dabbled in some plugins, released or not, so maybe would have some useful ideas here... wondering if some kind of in-between system is possible, perhaps with whatever the "custom display objects" stuff becomes.

I wonder if an "I'm ready!" callback wouldn't be useful in some places, say with the splash plugin or asynchronous texture loads.

Plugins-wise, I need to eventually nail down some edge cases that [luaproc](https://marketplace.coronalabs.com/corona-plugins/luaproc) needs to handle, painful as this sounds. :frowning_face: