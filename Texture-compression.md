One of my plugins lets you load images from several formats. Many of these reify in a compressed format, though in that case they were all normalized to RGBA and friends. However, providing the "expected" form is an interesting prospect as well.

Apparently it's not too hard to suss out the available extensions, e.g. see the comment about `GL_COMPRESSED_TEXTURE_FORMATS` [here](https://www.khronos.org/registry/OpenGL-Refpages/es2.0/xhtml/glCompressedTexImage2D.xml) for GLES2, then presumably cross-compare against enumerated extensions. Might be interesting to see about modding this into external textures, perhaps with subimages as an option.

I've long been wondering if something like [RygsDXT](https://github.com/Cyan4973/RygsDXTc) or similar would open up any possibilities, although I've probably forgotten what I had in mind. :smile:

This is low- to medium-priority.