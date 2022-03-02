**TODO**: Exploring whether a way to customize vertices (basically to write a "descriptor") makes sense and what its ramifications would be, etc.

It does look like a four-component texture coordinate would be handy in certain circumstances, e.g. when doing effects on sprites, in particular multi-pass ones; meshes could have two coordinate streams; also for software instancing.

This is very low-priority, mostly speculative.

**UPDATE**: This is essentially working (on Mac at least), with the [current WIP](WIPs).