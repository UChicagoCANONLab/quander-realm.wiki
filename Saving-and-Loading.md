# Intro

This project uses [Google Firebase](https://firebase.google.com/) to save and load user data. Firebase's _Realtime Database_ allows us to read and write data quickly and reliably.

The following sections will review some guidelines and requirements for implementing this system in a minigame.

# Save Files

There are two kinds of save files to consider for this project:

### Minigame Save File

* Contains only the data needed for a particular minigame to function
* This save file class will be unique to your minigame
* There will be 5 different minigame save file classes in total
* Becomes a part of the main save file

##### Example

**BBSaveData.cs** (Contains data for the Buried Treasure game)

```csharp
namespace BlackBox
{
    [System.Serializable]
    public class BBSaveData
    {
        public Wrapper.Game gameID = Wrapper.Game.BlackBox;
        public string currentLevelID = string.Empty;
        public bool IntroDialogueSeen = false;
    }
}
```

###### Requirements for creating a minigame save file class:

* It should include a variable of type `Wrapper.Game`, which is an enum representing your minigame
* It should use the \[System.Serializable\] attribute (required for JSON Serialization)
* It may contain primitive variable types and arrays of primitives
* If custom class types are required to be a part of your save file, those classes must be serializable as well

### Main Save File

* Contains data for all minigames (all separated from each other)
* As well as the rewards collected,
* The player's ID,
* etc.

**UserSave.cs**

```csharp
using System.Collections.Generic;
using UnityEngine;

namespace Wrapper
{
    [System.Serializable]
    public class UserSave
    {
        public string id = string.Empty;
        public string[] minigameSaves;
        public List<string> rewards;
        public bool introDialogueSeen = false;

        public UserSave(string idString = "", string rewardID = "");

        public void AddReward(string rewardID);

        public bool HasReward(string rewardID);

        public void UpdateMinigameSave(Game game, object data);

        public string GetMinigameSave(Game game);

        private string FormatString(string rawString);
    }
}
```

The main save file contains each minigame save file in `string` format, within the string array _minigameSaves_.

When **saving** your minigame's progress, you'll send your minigame save file, as an object, to the save manager (See Delegate section below), where the save manager will serialize your save file into a JSON string, store it in the player's main save file, and upload it to firebase.

When **loading** your minigame's save file, you'll receive it in string format. You'll then deserialize it into an object of your minigame save file type (syntax below).

In the below example of a player's main save file, you'll see the Buried Treasure save file (_BBSaveData.cs_) in string format stored at the 0 index of the _minigameSaves_ array. (The "gameID" represents the Wrapper.Game.BlackBox enum as an `int` because Firebase converts enums to ints)

<details>
<summary>Example of a save file:</summary>

![save](uploads/eea869348a89653247ffe5126c942196/save.PNG)

</details>

# Delegates and Syntax

### Saving

When a player's minigame save file has been changed - for example, after they've completed a level - you can use the delegate **UpdateMinigameSaveData** to push the changes up to Firebase.

##### Declaration

`public static Action<Game, object> UpdateMinigameSaveData;`

##### Usage

Given a `Wrapper.Game` (enum representing each minigame), and a particular minigame's save file as an `object`, this delegate will update the player's main save file and upload the new data to Firebase.

##### Syntax

`Wrapper.Events.UpdateMinigameSaveData?.Invoke(Game.BlackBox, BBSaveData);`

##### BBSaveData class (for reference)

```csharp
[System.Serializable]
public class BBSaveData
{
    public Wrapper.Game gameID = Wrapper.Game.BlackBox;
    public string currentLevelID = string.Empty;
    public bool IntroDialogueSeen = false;
}
```

### Loading

When it's required to load a player's minigame save - for example, when first opening your minigame - use **GetMinigameSaveData** to get it in string format. Then, deserialize it using JsonUtility to get an object of your minigame save file type. Like in the below example, it's recommended that you surround the deserialization process in a try-catch block just in case there's an issue with deserialization.

##### Declaration

`public static Func<Game, string> GetMinigameSaveData;`

##### Usage

* Given a `Wrapper.Game` enum, this delegate returns a save file object in string format.
* This string is a JSON string that can be deserialized (converted) into the save object related to your game.

##### Syntax

`BBSaveData saveData = Wrapper.Events.GetMinigameSaveData?.Invoke(Game.BlackBox);`

##### Example

**Deserialization process** for the Buried Treasure game

```csharp
public class BlackBoxGameManager : MonoBehaviour
{
    BBSaveData saveData;

    private void InitBlackBoxSaveData()
    {
        try
        {
            string saveString = Events.GetMinigameSaveData?.Invoke(Game.BlackBox);
            saveData = JsonUtility.FromJson<BBSaveData>(saveString);
        }
        catch (Exception e)
        {
            Debug.LogError(e.Message);
        }

        if (saveData == null)
            saveData = new BBSaveData();
    }
}
```