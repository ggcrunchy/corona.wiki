This would be something akin to [contentBounds](https://docs.coronalabs.com/api/type/DisplayObject/contentBounds.html), except in terms of texture coordinates, probably with members **uMin**, **vMin**, **uMax**, **vMax**. These would typically be in the range [0, 1], unless explicitly specified otherwise in a mesh. (Not sure about details for deformed quads.)

It is often useful to have [0, 1] ranges in shaders, most typically of the standard horizontal and vertical sort. However, say with sprites, the extents supplied in the vertices are less than useful, since they might not start at 0, end at 1, or both. A decent compromise is to supply, say, the center (u, v) in the vertex userdata and extract the range in the vertex shader. Unfortunately, this requires some intrusive actions like grabbing all the frames we want from our sprite sheet data, normalizing them, etc, which is a bit of a Don't Repeat Yourself no-no and also just annoying to manage. Versus say setting our sprite's current frame, fetching the **uvBounds**, then doing a simple calculation and setting the userdata from it.

There might also be some sprite-to-mesh use cases. However, the foregoing paragraph is my own main motivation.

This almost certainly belongs in the file with all the Lua proxies, where "contentBounds" is handled. Some investigation is needed to see if we can just follow its lead or if different types of objects need to be addressed.

**Update**: I've now added **textureBounds** and **textureVertices** to all shape objects (this includes images and sprites), via the path. This is maybe overkill but allowed one call site; they could be hoisted into the display objects proper if necessary. The names better reflects Corona's own terminology.

This is low- to medium-priority since it can be worked around.

**Update**: The pull request for this has been accepted and should wind up in a daily build soon.