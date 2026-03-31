# Prerequisites
- A Marrow Extended SDK Project
- [Noodled Events](https://github.com/holadivinus/Noodled-Events) Installed
# 
Go to the [latest release](https://github.com/notnotnotswipez/ROCKOUT/releases/latest) and download 
```
RockoutMapper.zip
```
and
```
RockOutPackage.unitypackage
```

### Extract the RockoutMapper into its own folder.
### Import the RockOutPackage unitypackage into your project. <br>

# Generating a Chart File
Open the RockoutMapper exe.

The mapper looks like this: <br> <br>
<img width="700" height="400" alt="mapperUI" src="https://github.com/notnotnotswipez/ROCKOUT/blob/23541e45c91e33e8b10bce55b0e7d1c2be71b24f/assets/mapperUI.png" />

## Using the Mapper
Press the load button to select a wav or an mp3.

When you select an audio file, it should load a waveform on the right, and start playing.

Press spacebar to stop.

Find the BPM of your song and input it.
### Your UI should now look something like this:
<img width="700" height="400" alt="mapperUI" src="https://github.com/notnotnotswipez/ROCKOUT/blob/e2b97ac8337d3317344601d4318738473fcf30e1/assets/mapperUIFitted.png" />

## Controlling the Mapper
## **Controls:**
**Spacebar:** Pause/Play Song <br>
**Scroll wheel:** Scroll through song <br>
**Left click and drag the waveform section on the right:** Scroll through song <br>
**Num keys 1-4 while song is playing:**  Place notes for corresponding lane <br>
**Left Click on Placed Notes:** Select the note <br>
**Left Control + Left Click on Placed Notes:** Select multiple notes <br>

**--- SELECTED NOTES ---** <br>
Left click and drag a selected note to adjust its position <br>
Press the delete key to remove selected notes <br>

## Finalizing the Chart
Press the Save button and save your named .roc file somewhere. You can call it anything you like, just make sure the file ends with .roc. <br>
<img width="700" height="60" alt="mapperUI" src="https://github.com/notnotnotswipez/ROCKOUT/blob/4d2952e560d315800693c85d62af84ec38d553d9/assets/rocExample.png" />

# To the Unity Editor
Make sure you have imported the RockOutPackage unitypackage.
### You need to import:
- Your desired .roc file
- Your desired audio file
- Your desired icon <br>
### Into your Unity project
### Go into the ROCK OUT folder you should have in the root of your assets folder.
### Go to ROCK OUT > Editor > MySong.prefab
<img width="400" height="150" alt="mapperUI" src="https://github.com/notnotnotswipez/ROCKOUT/blob/1b47dcb813d55abec2373aca1e350ee80aa60ce9/assets/PrefabPreview.png" /> <br>
### Drag out the prefab into your scene.
### Unpack the prefab completely.
<img width="700" height="450" alt="mapperUI" src="https://github.com/notnotnotswipez/ROCKOUT/blob/c20012200a61c036095559841901d4e65ec50720/assets/UnpackCompletely.png" /> <br>

### Open the ROCKOUT > Generator tool at the top of your toolbar.
<img width="705" height="60" alt="mapperUI" src="https://github.com/notnotnotswipez/ROCKOUT/blob/2c131127aba8f0204fb188794627a93cd811c67c/assets/toolbar.png" /> <br>

### Drag in the object you just unpacked into the "Song Parent" section on the Generator, then fill out everything necessary.
<img width="350" height="250" alt="mapperUI" src="https://github.com/notnotnotswipez/ROCKOUT/blob/a251ee921d669519e55f4443fe3c588fba275100/assets/generator.png" /> <br>
### Press "Populate Song", the name of the object should have changed.
### Save this object as a new prefab, this is what you will pack into a crate.

### Make a spawnable crate in your target pallet, the name of the crate is what will display on the UI ingame.
<img width="590" height="570" alt="mapperUI" src="https://github.com/notnotnotswipez/ROCKOUT/blob/12f49d0e1116a14d5661b859f5b55a7c9a690bd3/assets/crateCreation.png" /> <br>

### Finally, add the "Rockout" tag to your crate (Must be exactly as typed), you are done and can now pack the pallet.
<img width="610" height="450" alt="mapperUI" src="https://github.com/notnotnotswipez/ROCKOUT/blob/b7e82fe6c942269b2b4a4a9da6c836a251ca328f/assets/addTheTag.png" /> <br>

# Things to note
### You can have MULTIPLE song crates in one pallet (This should be obvious)







