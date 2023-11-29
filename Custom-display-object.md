(This is exploring the idea proposed [here](http://web.archive.org/web/20190201134239/http://feedback.coronalabs.com:80/forums/188732-corona-sdk-feature-requests-feedback/suggestions/3606178-copycat-object), in light of having begun to explore the source.)

(This is a rather large idea and I don't even consider what follows a first draft.)

It's looking like the practical way to effect this, rather than allow arbitrary Lua functions, is to emit custom commands (how to allocate and look these up?) into the buffer, then read them out again.

An example command might be a "synchronize frame buffer" such as linked above, where such a command was somehow associated with both the "screen" and another frame buffer (what if the same?), e.g.
```
local sync = PLUGINXYZ.SyncFrameBufferCommand()

sync:Associate(canvas) -- will sync this canvas to screen contents

group:insert(sync) -- do sync...

group:insert(object) -- ...lower / later in hierarchy, an object referencing the canvas in its fill
```

**TODO**: [This](http://www.songho.ca/opengl/gl_pbo.html) and [this](https://stackoverflow.com/questions/47443422/pixelbuffer-object-and-glreadpixel-on-androidarcore-blocking) are relevant.

Another use case would be to temporarily enable a state, such as the following:
```
local stencil = PLUGINXYZ.MakeStencilFactory()

stencil:SetFunc("always") -- etc.

group:Insert(stencil.EnableCommand()) -- naming convention a bit awkward :/

group:insert(object) -- stuff using stencil state...

group:Insert(stencil.DisableCommand())
```

Commands like this could probably goof up your hierarchy if you don't balance them or mistakenly remove one. I'm thinking a subclass built around this pattern would help, where say it keeps a counter and auto-decrements it if you run off the end of the current group. (This needs some thought for abusive or pathological cases.)

If the group can be reviewed first we get some other opportunities, such as playing with our display objects. For instance:
```
local group1 = display.newGroup()
local group2 = display.newGroup()

group2.x = 400

local replicator = PLUGINXYZ.NewReplicator()

group1:insert(replicator.StartGathering()) -- might rather just be a property, since should only be one of them?

group1:insert(object1) -- remember this object...
group1:insert(object2) -- ...and this one et al.

group1:insert(replicator.StopGathering()) -- probably another "stop if end of group reached" thing

group2:insert(replicator.Inject()) -- will "re-draw" objects #1-N, but with whatever settings group 2 has in effect,
                                   -- such as its local coordinates
```
It would be up to the library to decide what's worth gathering, e.g. just images, sprites, and friends or even other commands. (Also, again, a few internal safeguards against malformed data should be provided.) In pseudo-code, the above
might just put the appropriate display commands into its own storage then, if it finds an "Inject", emit them into the command buffer proper. The original versions would behave normally.

(This would actually realize an old proposal of mine, cf. link up top.)

A more sophisticated example of the foregoing would be swap out the shaders, textures, or other properties of the gathered objects when injected. I don't have a great idea of how the API would look, but imagine a sort of "fat" commands, where the original display commands are nestled between a setup / restore command pair.

(I think the material proposed [here](http://web.archive.org/web/20161203235819/http://feedback.coronalabs.com/forums/188732-corona-sdk-feature-requests-feedback/suggestions/7608987-display-object-instancing) and [here](http://web.archive.org/web/20161203234510/http://feedback.coronalabs.com:80/forums/188732-corona-sdk-feature-requests-feedback/suggestions/7609740-display-object-instancing-part-2-adding-data) deserves consideration as well, e.g. the "chunked" data section suggests ways to steer the API.)

(Ideally whatever finally results could be accommodated to plugins for new commands, but this suggests abstracting the useful set of operations into utilities, say in `CoronaGraphics.h`.)

Regarding this last parenthetical, it seems, if the plugin is allowed to inject geometry, update the texture, update the program, and the uniforms, maybe this is enough and sufficiently general? Many of the "advanced" uses will not even touch these things.

Other example commands might be taking statistics / timings or monolithic actions such as a 3D scene or invocation of an external compute API.

This is very high-priority, but I don't feel I've got all the pieces yet.