Something like [this](https://stackoverflow.com/a/1201014) and [this](https://stackoverflow.com/questions/36720383/sharing-memory-between-32-bit-and-64-bit-processes-in-windows) could ostensibly be used for larger memory buffers, such as image data (whether or not they're kept around), that are rarely actually touched, in the _very_ common case that we actually have a 64-bit CPU, e.g. drill down on Steam's [hardware & software survey](https://store.steampowered.com/hwsurvey) for "OS version".

The gist would be to maintain an auxiliary process where these could be allocated and shared.

There are probably further opportunities for using a lot of 64-bit SIMD and other operations and libraries. (TODO: list some of these)

Also explore "enclaves", which seem to be available at least on more recent desktop OSes / hardware. Authentication possibilities?