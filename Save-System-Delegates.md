## 1. UpdateMinigameSaveData / SaveMinigameResearchData

#### Declaration

`public static Action<Game, object> UpdateMinigameSaveData;`
`public static Action<Game, object> SaveMinigameResearchData;`

#### Usage

Given a "Game" (enum representing each minigame), and a particular minigame's save file object, these delegate will update the player's main save file and upload the new data to the cloud. `UpdateMinigameSaveData` saves game data and `SaveMinigameResearchData` saves research data. 

#### Syntax

`Wrapper.Events.UpdateMinigameSaveData?.Invoke(Game.BlackBox, BBSaveData);`
`Wrapper.Events.SaveMinigameResearchData?.Invoke(Game.BlackBox, BBResearchData);`

<details>
<summary>BBSaveData class (for reference)</summary>

```plaintext
[System.Serializable]
public class BBSaveData
{
    public Wrapper.Game gameID = Wrapper.Game.BlackBox;
    public string currentLevelID = string.Empty;
    public bool IntroDialogueSeen = false;
}
```

</details>

## 2. GetMinigameSaveData

#### Declaration

`public static Func<Game, string> GetMinigameSaveData;`

#### Usage

* Given a "Game" enum, this delegate returns a save file object in string form.
* This string is a JSON string that can be unserialized (converted) into the save object related to your game.

#### Syntax

`BBSaveData saveData = Wrapper.Events.GetMinigameSaveData?.Invoke(Game.BlackBox);`

#### Example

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

## 3. GetPlayerResearchCode

#### Declaration

<span dir="">`public static Func<string> GetPlayerResearchCode;`</span>

#### Usage

Returns the current user's research code. If there is no user logged in or there's an error in retrieval, it will return an empty string.

#### Syntax

`string rCode = Wrapper.Events.GetPlayerResearchCode?.Invoke();`