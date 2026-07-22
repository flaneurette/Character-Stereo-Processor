# Character-Stereo-Processor
A Reaper DAW plugin

A character stereo field plugin that also uses primitive physical modeling, very naive though, but it works like a charm.

It also has a neat animation I came up with.

Functions:

1. Stereo field.
2. Haas delay
3. "Character"
4. Small reverb chain.
5. Low pass filter.

Tested on Ubuntu 24, Linux.

<img src="https://i.imgur.com/bmJWp0o.png" />

I wasn't experienced with JSFX, so I had the help of AI. This also sped me up, because I didn't felt like reading the documentation. I also was procrastinating on making music and didn't want to burden the forum with too many questions and JSFX. Plus, I learned how to do it with examples.

Attached the script.

How to save it in Reaper:

    Copy all the code
    In Reaper, go to FX > New FX (Chain)
    Click the FX button in the FX chain window
    Choose "Add" > "Custom Effect"
    Paste your code into the editor
    Click "OK" to save it as a .jsfx file
    The file will automatically be saved in Reaper's effects folder

Or manually:

    Create a new text file
    Paste your code
    Save with a .jsfx extension (e.g., CharacterStereoWithReverb.jsfx)
    Place it in your Reaper effects folder (usually Documents/REAPER/Media/Effects/)

The .jsfx extension tells Reaper this is a JSFX plugin that will work with your stereo field processor.

Discussion:
https://forum.cockos.com/showthread.php?t=310222
