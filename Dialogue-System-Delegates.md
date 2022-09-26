## 1. StartDialogueSequence

#### Declaration

`public static Action<string> StartDialogueSequence;`

#### Usage

* Given the `SequenceID` of a dialogue sequence, this delegate will open the Dialogue UI on top of whatever is on-screen and display the specified dialogue sequence.
* Sequence IDs can be found in the [QZ Copy and Dialogue](https://docs.google.com/spreadsheets/d/1zjblUaQT0D2-LVfXIxzM8xsCNDtG2HRKk9U4faBMLZ4/edit#gid=1718463784) spreadsheet.

#### Syntax

`Wrapper.Events.StartDialogueSequence?.Invoke("W_Tutorial");`

## 2. DialogueSequenceEnded

#### Declaration

`public static Action DialogueSequenceEnded;`

#### Usage

* This is a special case. It's not meant to be invoked, but instead listened for.
* This delegate is invoked by the DialogueView whenever a dialogue ends and the DialogueView is closed

#### Syntax

* In any class, we can subscribe to a delegate by typing:
  * `Wrapper.Events.DialogueSequenceEnded += <your callback function's name>`
    * Note the **+=** operator used.
  * The call back function specified will run whenever this delegate is invoked.
* It's very important that we also unsubscribe from a delegate for when the class is destroyed by typing:
  * `Wrapper.Events.DialogueSequenceEnded -= <your callback function's name>`
    * Note the **-=** operator used.
  * This will ensure that the delegate won't try to call the function when the class no longer exists (that would result in a null ref exception)
* If the class inherits from MonoBehaviour then the best place to put these lines of code are the OnEnable() function and OnDisable() function provided by Unity:

```csharp
public class BlackBoxGameManager : MonoBehaviour
{
    private void OnEnable()
    {
        Events.DialogueSequenceEnded += UnPauseGame;
    }

    private void OnDisable()
    {
        Events.DialogueSequenceEnded -= UnPauseGame;
    }

    private void UnPauseGame()
    {
        // UnPause code
    }
}
```

* If the class doesn't inherit from MonoBehaviour, it's best to do this in the **constructor** and **destructor** functions:

```csharp
public class BlackBoxGameManager
{
    public BlackBoxGameManager()
    {
        Events.DialogueSequenceEnded += UnPauseGame;
    }

    ~BlackBoxGameManager()
    {
        Events.DialogueSequenceEnded -= UnPauseGame;
    }

    private void UnPauseGame()
    {
        // UnPause code
    }
}
```

## 3. CloseDialogueView

#### Declaration

`public static Action CloseDialogueView;`

#### Usage

This will instantly close the Dialogue UI.

#### Syntax

`Wrapper.Events.CloseDialogueView?.Invoke();`

## 4. PrintDialogue

#### Declaration

`public static Action<string> PrintDialogue;`

#### Usage

* Mostly for testing. Given the `SequenceID` of a dialogue sequence, this delegate will print each dialogue from that sequence in Unity's console log.
* Sequence IDs can be found in the [QZ Copy and Dialogue](https://docs.google.com/spreadsheets/d/1zjblUaQT0D2-LVfXIxzM8xsCNDtG2HRKk9U4faBMLZ4/edit#gid=1718463784) spreadsheet.

#### Syntax

`Wrapper.Events.PrintDialogue?.Invoke("W_Tutorial");`