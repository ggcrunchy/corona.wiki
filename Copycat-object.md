**TODO**: Fill this in!

(This is basically revisiting the idea [here](http://feedback.coronalabs.com/forums/188732-corona-feature-requests-feedback/suggestions/3606178-copycat-object) in light of some ideas hashed out in the other page mentioned next.)

Other possibilities for the name: follower, mimic, shadow. The last one already has graphical connotations, though (in fact, this would be a handy use for it). The names are never quite right, since the ability to make individual properties independent (not just via the parent) would be quite helpful.

There are some opportunities here that present themselves, for instance re-introducing objects into the rendering stream as suggested [here](https://github.com/ggcrunchy/corona/wiki/Custom-display-object). This is probably the more natural and general way to do so, for that matter.

In reviewing a bit, probably **graphics** or display object methods would provide a means to do this, where supported (it's genuinely difficult for some cases, e.g. groups, lines, meshes), or else the objects in question could expose such a method, if it was felt that the result could measure up to the challenge!

Once instantiated, the relevant properties could probably be enumerated, on first use, by what the object in question provides, otherwise providing **nil**. (**TODO**: Off-hand, three different means of instantiation.) Before submission, would query a dirty flag and synchronize propertties.

In practice we might want to be explicit that we're using a copycat? So, e.g. stuff like `xCopy` or `setFrameCopy()`, although that looks a little annoying. Not sure here.

Sub-properties, such as the different fields of a fill, would also be useful to configure, if not too difficult. In any case, swapping out the texture or shader would offer benefits as well.

In looking through the code, it seems like a matter of deciding which `RenderData` to draw from, probably suggesting how to handle some of the memory concerns.

Some things, given their current list of behaviors, would be "easy" to do, e.g. circles, rects, polygons, probably images and sprites, maybe emitters.

Meshes seem feasible although we'd need to resync the lists if allowed to only modify individual vertices, uvs, etc.

Lines present a complication, since adding vertices is cumulative and there's no "correct" way to proceed once the two diverge. Text is like this as well. Then again, copycats of these would be useful even were these features blacklisted.

The various group-ish things (vanilla groups, containers, snapshots) also seem like major headaches, and probably worth just omitting. In particular, allowing the copycat to appear in the original's tree sounds like a disaster waiting to happen.

---

---

This is medium- to high-priority, if it does ultimately seem the way to go.