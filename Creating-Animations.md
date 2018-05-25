The animation handler is still in its infancy, but I think I've established a good work flow in developing animations.
# What you'll need:

* Latest Version of Blender: https://www.blender.org/
* NifTools Blender Plugin: https://github.com/niftools/blender_nif_plugin/releases
* ToolsPack to work with Blender 2.7 by Anton 0028: https://www.nexusmods.com/skyrim/mods/62065/
* 7zip: https://www.7-zip.org/
* FNIS: https://www.nexusmods.com/skyrim/mods/11811
* Basic Knowledge of animating in Blender (or just google the info you need)


# Setup

1.  Install Blender by running the installer.
1. Install the NIfTools Plugin by going to File->User Preferences->Add-ons Tab and clicking on Install from File. Make sure the plugin is activated.
1. Unzip the ToolsPack into a work folder with 7zip. You're most concerned with Animation Tools N3.

# Animation
1. Open the example blend file inside the folder (either one will do).
1. In Object Mode (Check the bottom of the main screen), press Control-A to select all objects
1. Press Shift-D to duplicate the objects, and right-click to cancel the transformations.
1. Rotate the objects 180 degrees by pressing R then Z then typing in 180 to face the second object set towards the other (skip this if you want the actor facing some other way) Remember how the actor is supposed to face in degrees (default will be towards the main actor
1. Move the second object away from the other object some number of units, depending on how you want the animation to start. I recommend 100 units. You need to remember how much you moved it. Press G then Y then 100.
1. Setup the render settings by going on the right panel, clicking on the camera icon, and setting the framerate and the Frame Range. I still haven't found an adequate setting for the framerate, so I recommend 60 frames/sec. Your Frame Range is going to depend on your frame rate and how long you want the animation to be. Set it to 120 at the start (2 seconds) and increase it as you build your animation.
1. Click on the black square icon in the bottom left corner next to the word "console" and select Timeline to help you animate.
1. Start animating the two actors! Some tips:
    * Skeletal scaling is not allowed! You can only change bone location and rotation! Scaling can/will be done later on.
    * Try to avoid moving the actual bones themselves, it's way too complicated. Instead, use the nodes labeled "Controller", "Driver","Constrain", and "TGT" at the start, which will move the skeleton with limits, like real movement.
    * Make sure you stay in pose mode for both skeletons!
    * Use the dope sheet to manipulate keyframes and the graph editor to change how the skeletons move between frames!
    * SAVE OFTEN FOR PETE'S SAKE.
1. Once the animation is completed, save one last time. Now you need to separate the two actors. I recommend deleting the second actor, and WITHOUT SAVING OVER THE MAIN FILE, export it by itself. Reload the file, then delete the first actor, move the second actor to the original position (moving it back 100 units, rotating it another 180 degrees), then export it by itself.
1. To export, there's a script on the left side of the screen. At the bottom of that window is a button called "Run Script". Make sure that you have the skeleton selected in pose mode, then hit that sucker!
    * If you happened to lose the script (closed the panel, edited it accidentally, just wanted to work in a clean blender workspace), just grab it from the original example file and paste it into the text editor. Also, the blend file must be in the same directory as the skeleton.txt file in the Animation tools folder. It's probably best to move your .blend file there while converting things.
1. After you export an animation, it will be saved in the same directory as the blend file as "zBoneKeys.txt". To convert it to a .hkx file, run convert.bat inside the Animation Tools N3, which is likely where you saved the blend file. You may need to advance the console by pressing buttons. This will leave you with a empty_new.kf file and an empty_new.hkx file. This is what you want. Rename it something you'll remember (I recommend calling them the name of the animation and suffixing the files with "a" and "b" to distinguish them.
# FNIS.
1. Setup your mod directory with Data\Meshes\Actors\character\animations\<Your Mod> and put your .hkx files in the last folder.
1. Create a .txt file called FNIS_<Your Mod>_List.txt and open it.
     * You may want to consult the modder's resource in the FNIS files in order to properly set your animation settings properly, but these are the settings that worked for me (so far):

    b -1,h,B1.2,TN <Animation Event>a <Animation File>a.hkx
    b -1,h,B1.2,TN <Animation Event>b <Animation File>b.hkx
    Where animation event is the string that will be used to call your animation from the script and the animation file is the generated hkx. You need two entries, one for each animation, so make sure they are identifiable (again, I suffixed them with "a" and "b" above).
 1. Open up the generator by going to Fores New Idles in Skyrim - FNIS\tools\GenerateFNIS_for_Modders wherever you installed it, click Generate Mod Behavior, and picking the FNIS List file you just wrote. This will create a behavior file in Data\Meshes\Actors\character\behaviors in the mod directory.

# SCV
You may want to have the animation running in blender for reference.
1. Load up whatever program you use for scripting (I recommend Atom!) and create a new psc file extending Quest.
1. Optional: Import "SCVAnimCreate" so that you don't have to prefix the following commands.
1. In an OnInit event, run "createAnimationBase" and save the Int variable it returns. You need:
    * The name of animation (just something to recognize it with)
    * The type of animation it is (right now only supports "Oral" and "Anal")
    * The race of the pred as a string (right now only supports "Human")
    * The race of the prey as a string (supports "Human" and "Wolf")
    * The size rank of the animation. This compares the size of the prey relative to the size of the pred and puts them into tiers. For roughly 1:1 actors, use size 0
    * The situation the actors are in. Available options right now are "Combat", "Stealth" and "Normal"
Int Anim = createAnimationBase("ThroatGrabSwallow01", "Oral", "human", "human", 0, "Combat")

1. After getting the Int Variable, feed it into the other functions in SCVAnimCreate to add options to the animation
    * The animation system works in Stages, wherein each Stage is a potential event that occurs. All animations start at stage 0, and increase from there. To move from stage to stage, you need to set a timer that details how long after this stage is the next stage. All stages must end at a stage as well, therefore, there must be at least one timer the length of the animation or shorter.
    * The animation system also uses Positions, which represent actors. Right now it only supports two actors (Position 0 (Pred) and Position 1(Prey)). Other configurations have not been tested, and do not have implementation at the moment.
    * Actor Offsets: These dictate where the actors are moved in relation to the main actor (Position 0). As such, these only apply to Positions 1 and above.
        * Distance is the distance away from the main actor in Skyrim Units (which are the same as Blender Units, apparently. For the example animation above, set to 100
        * Orbit Degree: This will rotate the actor around the main actor X degrees while keeping the same distance.
        * Height: The Z position relative to the main actor. Usually you want it set to 0, though if you want the actor above the main actor set it to a positive value.
        * Facing: the direction that the actor is facing relative to main actor in degrees. 0 will have the actor facing the main actor.
    setActorOffset(Anim, 0, 1, 100, 0, 0, 0)

    * Animation: This will send the specified animation event to the actor in the Position at this Stage. This will be Animation Event that you set when you wrote the FNIS_*_List file
    setAnimation(Anim, 0, 0, "SCV_ThroatGrabSwallow01aEvent")
    setAnimation(Anim, 0, 1, "SCV_ThroatGrabSwallow01bEvent")

    * Timer: Already discussed this, sets the time until the next event in seconds. Use your animation in blender for the timing.
    setTimer(Anim, 0, 1.5)

    * Bone Scales: This is a list bones that will be scaled at this Stage. Try scaling the bones in Blender to see which ones need to be scaled and to what extent. All scaled bones will be set back the way they were after the animation is complete.
    setBoneScale(Anim, 2, 1, "NPC Neck [Neck]", 0.1)
    * Morphs: If you know of a bodymorph to apply, you can do so here. Works the same as bone scales.
    setMorph(Anim, 3, 0, "SCLBigBelly", 30)

    * Events: This will send out a mod event with this ID at the event, with the principle actors, the animation name, the threadID of the animation handler, and the current stage.
    setEvent(Anim, 2, "SCVGrabAnimationEvent01")

    * Schlong State: If the actor is compatible, this will set the erection state of their schlong to the int value inputted. I think it ranges from 0-100 with 0 being flaccid
    setSchlongState(Anim, 4, 0, 50)

    * Open Mouth: This will open or close the actors mouth at this point. 0 is closed, 1 is open.
    setOpenMouth(Anim, 1, 0, 1)

    * Set alpha: This will change the alpha value of the actor to the specified value. Float, 0 = invisible, 1 = opaque.
    setAlpha(Anim, 5, 2, 0.5)

    That's it for now! Compile the script, attach it to a quest that runs at startup, and distribute your esp along with the animation and behavior files.
