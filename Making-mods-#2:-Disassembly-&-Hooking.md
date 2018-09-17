# Let's get started

[Make sure you've set up the Mod Loader SDK](https://github.com/minecraft-linux/server-modloader/wiki/Making-mods-%231:-Basics-&-setting-up-the-SDK)

You'll want a disassembler. [IDA Freeware](https://www.hex-rays.com/products/ida/support/download_freeware.shtml) is a really good candidate for what we're doing. The other disassemblers that you can use include Binary Ninja, Hopper, and objdump. In this tutorial, I'll be using IDA.

Load the `bedrock_server` in IDA and get yourself a coffee in the meanwhile (as it takes around ~10 minutes or so to load the file).

IDA has two (or three) important views you'll want to use: **IDA View** (the place with text) and **Exports** (or **Functions** in the window on the left, which **will not contain static members, but only functions**). As mostly everything is exported in the server, you can search in the Exports window just fine. You can also bring up the **Names subview** (View->Open subviews->Names), which is like Exports, but should show a few more symbols (you shouldn't need to care about it) and you can also show the super-useful **Strings subview** (View->Open subviews->Strings) which basically indexes the binary and lets you search for fragments of text in the binary. This is way faster than using the built-in search functions in the Search menu.

Make sure to be ready to learn some amd64 assembly in the process ;) Note that HexRays also has a "decompiler" product (I'd say the output is mediocre though), which is rather expensive, but it could assist you in reverse engineering the binary, especially if you're new to assembly code. If you manage to get a copy of it, there's a useful open-source extension for it called **HexRays CodeXplorer** which should greatly assist you in reverse engineering structures. Note that I (MrARM) do not use the decompiler and instead read the disassembly, however most of the other people in the community do use the decompiler.

