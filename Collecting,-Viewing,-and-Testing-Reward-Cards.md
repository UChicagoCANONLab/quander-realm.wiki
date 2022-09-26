# Viewing Reward Cards

There are two instances where one can view reward cards:

* The first is through the **Reward Journal**, where all collected rewards are displayed.
  * To open the Reward Journal, navigate to the main map, then click on the "Keep Out" button.
* And second, when a player collects a reward after successfully completing a level associated with a reward. This action will pop up a display panel for the reward card.
  * This panel is a work in progress as of **8/1/22**, so this will currently only display a message in the console log
  * This is also something that needs to be implemented in each minigame. (Instructions below)

# Adding Rewards to the Player's Save File

There are again two ways to add rewards to a player's save file:

## From the Debug Panel

This method is just for testing, and it's only available in-engine and in development builds.

### Steps

1. Make sure you have the latest changes from the _wrapper_ branch merged into your branch
2. Make sure you've imported the latest content from the content sheet
   * In Unity, go to `Top Menu > Tools > Content Importer > Select "RewardCard" on the left side of the Content Importer window > Click the "Import Manifest" button at the bottom right of the same window`
   * The console log will tell you when the import is complete, or if there were errors. In which case, reach out to me.
   * Close the content importer window
   * Hit Play
3. After logging in, Click on the "Debug" button on the top left corner of the game screen
4. On the bottom right panel, Select the Add_Reward option
5. Enter a reward ID in the input field below (reward IDs are found in the [QZ Copy and Dialogue sheet](https://docs.google.com/spreadsheets/d/1zjblUaQT0D2-LVfXIxzM8xsCNDtG2HRKk9U4faBMLZ4/edit#gid=1718463784) under the **RewardJournal** tab)
6. Click "Submit"

This will add the reward with the specified ID to the player's save file. So the next time the Reward Journal is opened from the main map, the reward card will appear under the appropriate section.

## Through Code

This is how it must be implemented in each minigame so a player can collect all the available rewards.

> **Note**: Make sure you have the latest changes and content by following steps 1 and 2 from the above list under the section "From the Debug Panel".

> See page [Reward System Delegates](api-documentation/reward-system-delegates "Reward System Delegates") for more details.

Use the event **CollectAndDisplayReward** to give the player a reward.

### Declaration

`public static Action<Game, int> CollectAndDisplayReward;`

### Syntax

`Wrapper.Events.CollectAndDisplayRewards?.Invoke(Wrapper.Game.BlackBox, 1);`

Where _Wrapper.Game.BlackBox_ is an enum that represents a minigame, and _1_ is an int that represents the level that the player just completed.

### Behind the scenes

When this Action(or Event) is called, The Save system will:

* Check if there is a reward associated with the level number and minigame, and if there is,
* Add the reward to the player's main save file, and
* Pop up a display panel showcasing the reward

> It is safe to call this event every time because the process of adding a reward and displaying a panel will only happen once for a particular reward. So if the player already has the reward for a certain level they won't see it again.

### Example

In the BlackBox minigame, this is done at the end of a level when the player successfully completes the level.

```csharp
public class BBGameManager : MonoBehaviour
{
    private float rewardPopupDelay = 0.5f;

    // Called whenever the player clicks on the "Submit" button to check if they beat the level
    private void CheckWinState()
    {
        int numCorrect = mainGridGO.GetComponent<MainGrid>().GetNumCorrect(level.nodePositions);
        bool levelWon = totalNodes == numCorrect;

        if (levelWon)
        {
            saveData.currentLevelID = level.nextLevelID;
            Events.UpdateMinigameSaveData?.Invoke(Game.BlackBox, saveData);
        }
        else
        {
            livesRemaining--;
            BBEvents.UpdateHUDWolfieLives?.Invoke(livesRemaining);
        }

        WinState winState = new(totalNodes, numCorrect, levelWon, level.number, livesRemaining);
        Routine.Start(DisplayPlayerFeedBack(winState));
    }

    private IEnumerator DisplayPlayerFeedBack(WinState winState)
    {
        BBEvents.UpdateEndPanel?.Invoke(winState);

        if (winState.levelWon)
        { 
            yield return rewardPopupDelay;
            Events.CollectAndDisplayReward?.Invoke(Game.BlackBox, level.number);
        }
    }
}
```

> **Note:** The order of operations can be different for your minigame. In the above example, the `CollectAndDisplayReward` event is called at the end of everything because the BlackBox minigame has an end panel that displays results whether the player beats the level or not and we want the reward displayed after that.