## 1. CollectAndDisplayReward

#### Declaration

`public static Action<Game, int> CollectAndDisplayReward`

#### Usage

Given a `Wrapper.Game` enum and the level number `int` of the recently completed level, this delegate will:

* Check if there is a reward associated with the level number and minigame, and if there is,
* Add the reward to the player's main save file, and
* Pop up a display panel showcasing the reward

> **Level-Reward associations** are defined in the [QZ Copy Spreadsheet](https://docs.google.com/spreadsheets/d/1zjblUaQT0D2-LVfXIxzM8xsCNDtG2HRKk9U4faBMLZ4/edit#gid=1718463784). In the **RewardJournal** Tab, edit the **level** column for each reward to define which level will give the player the particular reward.

#### Syntax

`Wrapper.Events.CollectAndDisplayReward?.Invoke(Wrapper.Game.BlackBox, level);`

## 2. IsRewardUnlocked

#### Declaration

`public static Func<string, bool> IsRewardUnlocked;`

#### Usage

* Given a `RewardID`, this delegate returns a boolean representing whether a reward with that ID has been unlocked by the player or not.
* Reward IDs can be found in the [QZ Copy and Dialogue](https://docs.google.com/spreadsheets/d/1zjblUaQT0D2-LVfXIxzM8xsCNDtG2HRKk9U4faBMLZ4/edit#gid=1718463784) spreadsheet in the RewardJournal sheet.
* **Note:** The section at the end of the statement below ( `?? false`) is required by C# in case a null value is returned. This avoids a null reference exception by setting the default value to false.

#### Syntax

`bool isUnlocked = Events.IsRewardUnlocked?.Invoke("bb_05") ?? false;`

#### Example

```csharp
public class CheckUnlocked : MonoBehaviour
{
    bool isUnlocked;

    public bool IsUnlocked()
    {
        isUnlocked = Events.IsRewardUnlocked?.Invoke(id) ?? false;
    }
}
```