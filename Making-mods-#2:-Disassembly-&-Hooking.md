# Let's get started

[Make sure you've set up the Mod Loader SDK](https://github.com/minecraft-linux/server-modloader/wiki/Making-mods-%231:-Basics-&-setting-up-the-SDK)

You'll want a disassembler. [IDA Freeware](https://www.hex-rays.com/products/ida/support/download_freeware.shtml) is a really good candidate for what we're doing. The other disassemblers that you can use include Binary Ninja, Hopper, and objdump. In this tutorial, I'll be using IDA.

Load the `bedrock_server` in IDA and get yourself a coffee in the meanwhile (as it takes around ~10 minutes or so to load the file).

IDA has two (or three) important views you'll want to use: **IDA View** (the place with text) and **Exports** (or **Functions** in the window on the left, which **will not contain static members, but only functions**). As mostly everything is exported in the server, you can search in the Exports window just fine. You can also bring up the **Names subview** (View->Open subviews->Names), which is like Exports, but should show a few more symbols (you shouldn't need to care about it) and you can also show the super-useful **Strings subview** (View->Open subviews->Strings) which basically indexes the binary and lets you search for fragments of text in the binary. This is way faster than using the built-in search functions in the Search menu.

Make sure to be ready to learn some amd64 assembly in the process ;) Note that HexRays also has a "decompiler" product (I'd say the output is mediocre though), which is rather expensive, but it could assist you in reverse engineering the binary, especially if you're new to assembly code. If you manage to get a copy of it, there's a useful open-source extension for it called **HexRays CodeXplorer** which should greatly assist you in reverse engineering structures. Note that I (MrARM) do not use the decompiler and instead read the disassembly, however most of the other people in the community do use the decompiler.

# Our first mod

First, make sure to read this page: [Hooking API](https://github.com/minecraft-linux/server-modloader/wiki/Hooking-API)

The goal of this tutorial will be writing a simple mod that makes arrows explode.

First, we'll have to hunt for the functions we'll want to use. The first one is a difficult one - one called after an arrow hits a block.

**ProTip:** You can press the Name column in IDA to sort by name - this is pretty useful.

Let's look for ::onHit functions. This limits us to only a few functions. You probably may at first consider `Throwable::onHit(HitResult const&)` to be the one. However, if you look at the inheritance tree of Arrow (look for `typeinfo for'Arrow`) you will find the following:
![Inheritance tree of Arrow (IDA screenshot)](https://mrarm.io/u/Clipboard%202018-09-18%2019-54-23.png)

You should be looking at the comment at the top of the screenshot - you can notice that Arrow extends AbstractArrow which extends Actor (which is how Entity is called in the Bedrock codebase - make sure to remember this!). Throwable is not mentioned in the tree, therefore we can more or less safely exclude it from our list of function of interest. Then there's the `ProjectileComponent::onHit(HitResult const&)`. It sounds interesting, but there's no way to quickly check it in IDA (as it's created as a component from their JSON system), so let's simply try to hook it.

*Note: You're probably wondering how to find the functions quickly. Well, there's no simple way. My first try was to filter the IDA Exports tab with `Arrow::`, but this didn't result in any related matches.*


