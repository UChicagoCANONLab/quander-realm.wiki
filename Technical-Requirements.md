# Code Related Requirements
>**Navigation**\
[Back to Technical Reqs](technical-requirements)\
[Next Section - In Engine Reqs](technical-requirements/in-engine-requirements)

# Namespaces

All code in all files should be enclosed within namespaces named after the respective minigame.

For example, a file related to the BlackBox game, called "Player.cs" :

```csharp
using System.Collections;
using UnityEngine;

namespace Blackbox
{
    public class Player : MonoBehaviour
    {
        private int num;
        private string str;
        
        private void Start()
        {
            //code
        }
    }
}
```
>**Navigation**\
[Back to Technical Reqs](technical-requirements)\
[Next Section - In Engine Reqs](technical-requirements/in-engine-requirements)

# Dialogue UI's Context Image Requirements
### **What is the Dialogue UI Context Image?**

The Context Image is an image that occasionally appears during a dialogue sequence.

![Example_ApproxMax_620x470](uploads/0180546ea7b658db1481080f21675146/Example_ApproxMax_620x470.png)

Context Images appear as supplemental images alongside a specific piece or pieces of dialogue in a dialogue sequence.

Context Images can be created and added to the project.

Anytime a designer or writer inputs content into the QZ Copy and Dialogue spreadsheet for any line of dialogue, they can include the path to a specific Context Image under the column labeled "Context Image Path".

If this is done, this is the player-facing experience:

* The specified Context Image will enter on-screen during those lines of dialogue in-game
* The specified Context Image will exit once the last line of dialogue that is tied to that Context Image is dismissed

---

### **Recommendations for Context Images that are created and added to the project**

The images we create need to keep the UI and characters on-screen in mind. We want these images to be large enough to comfortably view, but not so large that they accidentally clip into the characters or UI.

We hope this information below will help prevent the Dialogue UI Context Images from clipping into the characters!

#### **Approximate maximum dimensions:**

Below is a nice, large size that is also guaranteed to not clip into the characters and UI:

<details>
<summary>

#### **620px \* 470px (click here to show)**

</summary>

![Example_ApproxMax_620x470](uploads/459e3a38ef295e719da4a2f2fa15bbae/Example_ApproxMax_620x470.png)

</details>

#### **Other examples of sizes to compare for visual reference**

<details>
<summary>

#### **450px \* 470px (click here to show)**

</summary>

#### 

#### ![450x470](uploads/9fb265a032714e70e9a2c9e432640f47/450x470.png)

</details>

#### 

<details>
<summary>

#### **730px \* 330px (click here to show)**

</summary>

![730x330](uploads/de2bc5711bc31c4dae5018278794e498/730x330.png)

</details>

### **If you wanted to create images larger than 620px \* 470px...**

* Widths can exceed 620px -- HOWEVER, any image wider than 620px should make sure the height of that image **does not** exceed 330px
* With the above in mind, the maximum width should not exceed 730px

# > **Navigation**\
> [Back to Technical Reqs](technical-requirements)\
> [Previous Section - Code Related Reqs](technical-requirements/code-related-requirements)\
> [Next Section - Responsive Design and Canvas Setup Recs](technical-requirements/responsive-design-and-canvas-setup-recommendations)

# Folder Structure

Within each minigame's branch, the folder structure should look something like this:\
![fstruct](uploads/60e4d7bb31cb867116d2cd186cbf7928/fstruct.PNG)

Where there exists a `_Wrapper` folder for all _Wrapper assets_ and a `BlackBox` folder where _all_ the code and assets for the BlackBox game would go. (With some exceptions. See _Shared Unity Folders_ listed below)

Within your minigame branches, you shouldn't see folders related to other minigames.

> Note: This helps us keep assets and code siloed and also makes it easier to review merge requests.

# Shared Unity Folders

Unity forces restrictions on some folders such as `StreamingAssets` and `Packages` to be unique and in certain locations in the project.

> Here's some terminology for this section:
>
> - _Minigame Root Folder_- The folder under which all assets, folders, and code for a particular minigame should go. Exists at the root level in the `Assets` folder
> - _Minigame Sub Folder_- a folder containing assets for a particular minigame, but exists under a shared folder like `StreamingAssets` or `Resources`

### StreamingAssets

- Has to exist at the root level in the `Assets` folder
- It is recommended that devs don't use `StreamingAssets` so we can avoid mixing up assets between minigames but,
  * If it's essential for a minigame's features, assets must be under their own minigame subfolder under streaming assets and follow naming conventions
  * e.g. `BB_Cell` for a file related to the BlackBox minigame and `L_Maze` for a file related to the Labyrinth minigame)\
    ![streaming](uploads/0f1a3a6b7f00ed6d12f3c57915e259ba/streaming.PNG)

### Packages

- Has to exist at the same level as `Assets`.
- External packages related to all minigames and the wrapper will go into the shared `Packages` folder.\
  ![packages](uploads/39d8d90c4f70314e36ab472b22ba24fc/packages.PNG)

### Resources

- This one _doesn't_ have to be unique, each game can have it's own resources folder under their minigame root folders, but as far as Unity is concerned, all `Resources` folders are combined into one single folder when it searches for an asset in there. So naming conventions are important here.
- It is recommended that devs don't use `Resources` so we can avoid mixing up assets between minigames but,
  * If it's essential for a minigame's features, devs may do so as long as they follow naming conventions
  * e.g. `BB_Cell` for a file related to the BlackBox minigame and `L_Maze` for a file related to the Labyrinth minigame

# Other Special Folders and Files

Some folders such as `TextMesh Pro` or files such as `Jenkinsfile` may also be present under `Assets`. This is due to either the Unity Engine's practices or Filament's practices and need to be a certain way. Devs will see this in their minigame branches as well and should consider them a part of _Wrapper assets_.

# Text and _TextMesh Pro (TMPro)_

TextMesh Pro used to be a separate plugin but Unity has made it a native one and the primary format for text in the engine. All text in a minigame must use TextMesh Pro components in their prefabs or game objects instead of "text" components, because, apart from the many benefits and options TMPro offers, it also helps us with issues such as scaling for different devices, etc.\
![txt-vs-tmp-ugui](uploads/aac0ba71fb5abb53208be0aa3831b734/txt-vs-tmp-ugui.png)

During development, you may have to create _TMPro assets_ and these must exist within your own minigame root folders rather than in the `TextMesh Pro` plugin folder.

* <span dir="">For example,</span>
  * <span dir="">Raw files' location would be like this: `Assets > BlackBox > Fonts > FontName.ttf`</span>
  * <span dir="">and any TMP files we generate would be located here: `Assets > BlackBox > FontsTMP > FontName.TMP`</span>

# Naming Convention

As of now, there are but a few places where naming conventions are important, i.e.: `StreamingAssets` and `Resources`.

> Since minigame branches won't hold assets or code from other minigames, it's not necessary that we adhere to a strict naming conventions for assets in minigame root folders.

Wherever necessary, assets must be named as such:

* <span dir="">Use the pattern </span>`Prefix_AssetName_Variant`
  * Separate each section using underscores `"_"`
  * `Prefix` would be derived from the minigame's name: **BB**_AssetName_Variant
  * `AssetName` would be the short description of the asset: **<span dir="">BB_</span>Button**_Variant
  * `Variant` would describe the asset in more detail
    * Variants can be chained if need be: **BB_Button_Flat_Green**
* Sometimes, you may need to group certain assets by name for easier searching
  * In that case, use `Prefix_GroupName_BaseAssetName_Variant`
    * e.g. for a group of assets related to the Settings UI:
      * `BB_Settings_Button_Green`
      * `BB_Settings_Slider`
    * e.g.
      * `StreamingAssets`
        * `BlackBox`
          * `BB_Button_Green`
          * `BB_Slider`
        * `Circuits`
          * `Prefabs`
            * `C_Button`
            * `C_SymbolSpritesheet`
* In general, go from broader to more specific descriptions with each section
  * BB_Settings_UI_Button_Green
* Try to have only one file type per folder. Use `Textures/Trees`, `Models/Trees` and not `Trees/Textures`, `Trees/Models`. That way its easy to set up root directories for the different software involved, for example, Substance Painter would always be set to save to the `Textures` directory.

> **Navigation**\
> [Back to Technical Reqs](technical-requirements)\
> [Previous Section - Code Related Reqs](technical-requirements/code-related-requirements)\
> [Next Section - Responsive Design and Canvas Setup Recs](technical-requirements/responsive-design-and-canvas-setup-recommendations)

# Responsive Design and Canvas Setup Recommendations
> **Navigation**\
> [Back to Technical Reqs](technical-requirements)\
> [Previous Section - In Engine Reqs](technical-requirements/in-engine-requirements)\
> [Next Section - Testing Reqs](technical-requirements/testing-requirements)

## Art Prep

In order for your art assets to display crisply, we recommend all art assets to be built relative to these screen resolutions:

- 4:3 2048x1536
- 16:9 2731x1536

We also recommend building a screen first to a 4:3 aspect ratio (iPad), with accommodation to scale its width out to a 16:9 aspect ratio (most PC monitors).

All assets for Black Box and any shared UI assets will be created to-scale according to the recommendations written in this section.

A template .PSD file for mocking up your game to-scale can be found in the shared drive's UX/UI > Mockups folder: <https://drive.google.com/drive/folders/1-W6wzCtdFzxquQnIf1DJ9IMvAnEDtNv7>

## Canvas

If you are setting up a Canvas for your game, these are the recommended settings:

![SupportingMultipleResolutions01](uploads/aa54a0c1edf4a186466bcad5d8aa2e01/SupportingMultipleResolutions01.gif)

### Component: Canvas

**Choose either render mode:**

- Screen Space - Camera
- Screen Space - Overlay

"Camera" is recommended if you expect Particle Effects to render in front of your Canvas' assets, or if your game expects objects from Unity's world space to render in front of your Canvas' assets.

"Overlay" is recommended if you expect assets in your Canvas to always render in front of everything else on the screen.

If you're not sure which to use, set it to Overlay.

The default settings of either are fine to use.

**Camera Defaults:**

- Render Camera: Main Camera
- Plane Distance: 100
- Sorting Layer: Default
- Order in Layer: 0

**Overlay Defaults:**

- Pixel Perfect: False
- Sort Order: 0
- Target Display: Display 1
- Additional Shader Channel: Nothing

### Component: Canvas Scaler

- UI Scale Mode: Scale With Screen Size
- Reference Resolution: X - 2048, Y - 1536
- Match to Height = 1
- Reference Pixels per Unit: 100

While you can build to and set the Canvas Scaler to 1920x1080, this would set the 4:3 resolution to 1440x1080, which will result in assets displaying blurry when the game is played on iPads, so we do not recommend this.

## Required Canvas Components:

- **Canvas**
  * This component allows use of Unity's GUI tools and objects
- **Canvas Scaler**
  * This component handles scaling behavior across different aspect ratios for anything in this Canvas
- **Graphic Raycaster**
  * This component allows anything handled by this Canvas the ability to detect taps/clicks

> **Navigation**\
> [Back to Technical Reqs](technical-requirements)\
> [Previous Section - In Engine Reqs](technical-requirements/in-engine-requirements)\
> [Next Section - Testing Reqs](technical-requirements/testing-requirements)