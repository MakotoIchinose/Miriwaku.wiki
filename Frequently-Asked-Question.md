To anticipate frequently asked questions, here are the questions that are most likely to be asked first:

### Do I need to be a programmer to use the tools?

**No.** Despite the project requires you to install Visual Studio, it's only used to properly compile all the C++ code that is used for the project.

### Can I use Unreal Engine that I downloaded from Epic Games Launcher?

**Unfortunately, no.** Million Framework uses a modified version of Unreal Engine 4 in order to achieve high quality anime rendering, on par with high budget anime TV shows and movies. The anime shader is done in GBuffer pass as opposed to doing it in post process, so that it won't disrupt Unreal Engine 4's excellent post processing pipeline.

### Do I need to credit you for using Million Framework in my machinima?

**No,** as the code created in this project is licenced under MIT, and you held full responsibility for your creation. Although it would be nice to spread the word about this tool.

### Can I create my own outfit for the idols?

**Yes, if you have the skills to do so.** 

### Can I bring in assets from other sources into the Unreal project?

**Yes, you can.** Please note however that any additional assets coming from other sources must be contained outside `Content/MLTD` folder. This is done as to not disrupt the repository and prevent you from accidentally stashing changes to it. The `.gitignore` file will intelligently ignore any files you made outside `Content/MLTD folder`.

### Will this affect my Producer progression in Mirishita?

**No.** Million Framework is an Unreal Editor only machinima creation tool and does not interface with the actual game servers in any shape or form. Anything you create in Million Framework will not affect any kind of progression you have in the actual game.
