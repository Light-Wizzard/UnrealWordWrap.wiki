# Videos

I made the first video and game using Microsoft David
* [Microsoft David](https://lightwizzard.com/github/unrealwordwrap/video-1/audio/Video-1.mp3)

I decided to try AWS Polly
* [Amazon AWS Polly](https://lightwizzard.com/github/unrealwordwrap/video-1/audio/speech_20230126063649158.mp3)

This one was created with the voices from LOVO @ www.lovo.ai.
* [lovo.ai](https://lightwizzard.com/github/unrealwordwrap/video-1/audio/Video-1-Lovo.mp3)

Which one do you like better?

This is the Text:

This video will explain how I implemented Word Wrap in Unreal Engine's Text Render, this project is written in C++, and it can read and write files to the Content Folder. I use the Movies folder to make sure my text files get into the game once deployed.

I am using the latest Unreal Engine, right now it is 5.1. If you do not have a C++ project, click on Tools, then New C++ Class, scroll down to Blueprint Function Library, give it a name, and make sure to update that name in C++, for example, I named mine BFL Unreal Word Wrap (BFL_UnrealWordWrap), Unreal Engine adds a U so it becomes, UBFL_UnrealWordWrap, and you must rename the class name to whatever name you give it, or it will not compile.

You will have to rebuild the project in Visual Studio, so make sure you have the latest Visual Studio installed, I used the Free Community Edition.

Open up the Project Solution in Visual Studio, and add the two files, you can copy them into the Source folder under the name of your project.

You can see my Blueprints nodes to call the C++ function, which implements the LoadTxtFile function to read the text from a text file, I clean the file the best I can, Unreal Engine does not render all characters, if you find square boxes in your game, you know I missed some, file an issue.

The program I wrote to demo this, uses a UI to edit and save the file.

The Main Menu has this feature, it could be used to take notes as you play, and it has a menu that pops up with Q or the Escape key.

I needed a way to read files and wrap them, but I found the way most wrap functions work, most only wrap on spaces, instead this function takes into account all punctuations.

I do not have a sound room, and I am going blind, so I will let a computer speak for me.

I hope this function will help you with your application.