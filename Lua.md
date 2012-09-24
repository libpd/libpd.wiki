https://github.com/ghoulsblade/love-pd-audio
Is a Lua-Module wrapping LibPD and OpenAL for audio-output.<br>
It allows using PureData files for interactive audio in the Löve2D Game engine or in other lua scripted applications,<br>
as long as they do not block Lua-Module loading.<br>

Lua is a light-weight and extensible scripting language that is popular in gamedev. (wow,crysis,civ5,warhammer40k,fable2,...)<br>
Löve2D is a 2D game engine using lua that is sometimes used on GameJams.<br>
GameJam = get together with a bunch of people and trying to make a small game from scratch within 48 hours or so.<br>

Lua "modules" are an extension mechanism offered by lua to load additional functionality at runtime.<br>
In a nutshell it allows lua code to load a .dll (win) / .so (linux) / .dylib (mac) that contains a special interface function making stuff available in lua.<br>

This extension mechanism is a part of the lua scripting language and not specific to the Löve2D engine.<br>
Since Löve2D specific stuff wasn't needed when making "love-pd-audio", Löve2D isn't required to use it.<br>
"love-pd-audio" can be used unmodified by the lua commandline interpreter,
or in all programs using lua that do not explicitly block the module-loading feature.<br>
In retrospect it should have been named it lua-pd-audio, but it wasn't apparent from the start that it would become generic.<br>

For using it in lua, download the dll/so/dylib from https://github.com/ghoulsblade/love-pd-audio,<br>
add them and some mypatch.pd to the folder with the lua scripts,<br>
and then do this in their lua script files:<br>
`require("lovepdaudio") -- this loads the dll/so/dylib`<br>
`player = lovepdaudio.CreatePureDataPlayer("mypatch.pd")`<br>

at each mainloop step call<br>
`lovepdaudio.PureDataPlayer_Update(player)`<br>

and to make it interactive, when something interesting happens call<br>
`libpd_float("myreceiverobj", 3.1415)`<br>
or similar.

to try it out, install lua, make a checkout from github,<br>
change to the bin/ dir, and run<br>
`lua test.lua`<br>

At the time of writing (2012-09-22) there are no mac binaries yet,<br>
so if you're on mac you'd have to get it to compile first, which will involve fixing the makefile.<br>
Mac binaries are expected to become available in the next few weeks.<br>
