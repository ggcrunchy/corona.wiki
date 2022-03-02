In some of my plugins I've provided low-level overloads or variants of some functions, aimed at lowering some friction from C++ to Lua, in particular limiting garbage generation, by passing data as more or less raw bytes from one place to another.

At its simplest, this basically amounts to strings (read-only) or full userdata of some size (read or write). On the implementation side either would have `lua_objlen()` for bounds-checking. Various utilities suggest themselves, some of which I probably have to hand.

I'm thinking there are avenues for this, say a variant of the [capture](https://docs.coronalabs.com/api/library/display/capture.html) APIs that would dispense with the display object or file (I was asked about something to this effect with one of the aforementioned plugins) and supply the contents as a string or by populating the userdata. Some of the other ideas I mention elsewhere in the wiki would probably benefit as well, though obviously these are still nebulous.

For reference, the protocol I followed is [as follows](https://ggcrunchy.github.io/corona-plugin-docs/DOCS/ByteReader/policy.html), but this is a bit more heavyweight / open-ended since it was meant to share among various plugins.

This is low- to medium-priority but is fairly minimal.

**UPDATE**: The motivation here is somewhat like SDL's [RW_ops](https://wiki.libsdl.org/SDL_RWops), albeit with readable or writeable objects of some sort.

A tentative API has been provided [here](https://github.com/ggcrunchy/corona/blob/Memory/librtt/Corona/CoronaMemory.h) and [here](https://github.com/ggcrunchy/corona/blob/Memory/librtt/Corona/CoronaMemory.cpp), but has neither been tested nor incorporated into plugins or engine APIs.

