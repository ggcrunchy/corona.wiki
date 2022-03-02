[librtt.zip](https://github.com/ggcrunchy/corona/files/8165750/librtt.zip)

The above is a snapshot of recent work. It predates recent major Linux work and probably some other things, so merges might be difficult.

This incorporates PRs #1-4 and has "STEVE CHANGE", "/STEVE CHANGE", and "<- STEVE CHANGE" comments denoting
blocks or lines switched during "PR #5" development.

Some of this would stomp on, say, the Vulkan repo, if that were sync'd first.

`platform/apple/Rtt_ApplePlatform.mm` also has the following swath:

```
        // STEVE CHANGE removed end clear ops, frame ops, RendererDo
        
        (void*)CoronaRendererInvalidate,
    // STEVE CHANGE
        (void*)CoronaRendererRegisterStateBlock,
        (void*)CoronaRendererReadStateBlock,
        (void*)CoronaRendererWriteStateBlock,
    // /STEVE CHANGE
```

`platform/windows/Corona.Simulator.Native.Library.Win32/Main.cpp` needs similar changes.