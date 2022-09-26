# Intro

This project uses an events system built around C# delegates to call shared functionality. Call an event from anywhere in the game with one line of code to either trigger a function call and/or retrieve something.

These delegates exist in the Wrapper.Events class (Assets/\_Wrapper/Scripts/GameManagement/Events.cs) and are available to view.

> Each delegate is related to a certain system of the game. **Information about what each one does and how to use it** is will be present in separate pages and can be found on the right sidebar under the main API Documentation page.
>
> **Delegates that are meant solely for Filament's use won't be documented.**

## Actions and Funcs

Within the Wrapper.Events class, you'll see public, static `Action<T>` Delegates and `Func<T>` Delegates. These can be referenced from any code file provided they are fully qualified (for example, `Wrapper.Events.StartDialogueSequence`).

> Syntax will be explained in more detail below.

#### Action

* These are mapped to functions that don't return anything, so they're used to simply fire off a message with the expectation that some functionality has been triggered in the game.
* The type specified in the angled brackets are the arguments this action expects, there can be multiple.
  * e.g. `Action<string, int, float>` takes in a `string`, an `int`, and a `bool` and returns nothing.

#### Func

* Funcs on the other hand are mapped to functions that return something.
* The last type argument within the angled brackets is always the return type of this delegate. If only one type is specified, the delegate takes no arguments and returns the specified type.
  * e.g. `Func<bool>` takes no arguments and returns a `bool`.
  * e.g. `Func<string, int, bool>` takes in a `string` and an `int` as its arguments and returns a `bool`.

## Syntax for Calling Delegates

> The following examples will use the delegate `UpdateMinigameSaveData` to demo the required syntax. (More on how to use this delegate in the section called **Save System delegates**)

1. Since the Events class exists within the Wrapper namespace, delegates need to be fully qualified to be called.
   * e.g. `Wrapper.Events.UpdateMinigameSaveData?.Invoke();`
2. Alternatively, if you add the using statement `using Wrapper;` to the top of the file, you can skip the Wrapper part.
   * e.g. `Events.UpdateMinigameSaveData?.Invoke();`
3. The question mark `?` is a null check that avoids null reference errors.
4. `.Invoke()` is used to "invoke" or "call" the delegate only if the null check passes, and also gives us a chance to pass any arguments that the delegate requires within the parentheses.
   * e.g. `Events.UpdateMinigameSaveData?.Invoke(Game.BlackBox, BBSaveData);` where:
     * `Game.BlackBox` is an enum
     * `BBSaveData` is a class that represents the BlackBox game's save data

## Syntax for Subscribing/Unsubscribing to Delegates

* In any class, we can subscribe to a delegate by typing:
  * `Wrapper.Events.MinigameClosed += <your callback function's name>`
    * Note the **+=** operator used.
  * The callback function specified will run whenever this delegate is invoked.
* It's very important that we also unsubscribe from a delegate when the class is destroyed by typing:
  * `Wrapper.Events.MinigameClosed -= <your callback function's name>`
    * Note the **-=** operator used.
  * This will ensure that the delegate won't try to call the function when the class no longer exists, which would result in a null ref exception.
* If the class inherits from MonoBehaviour then the best place to put these lines of code are the OnEnable() function and OnDisable() function provided by Unity:

```csharp
public class BlackBoxGameManager : MonoBehaviour
{
    private void OnEnable()
    {
        Events.MinigameClosed += DestroyLanternObjects;
    }

    private void OnDisable()
    {
        Events.MinigameClosed -= DestroyLanternObjects;
    }

    private void DestroyLanternObjects()
    {
        // Code to destroy lanterns
    }
}
```

* If the class doesn't inherit from MonoBehaviour, it's best to do this in the **constructor** and **destructor** functions:

```csharp
public class BlackBoxGameManager
{
    public BlackBoxGameManager()
    {
        Events.MinigameClosed += DestroyLanternObjects;
    }

    ~BlackBoxGameManager()
    {
        Events.MinigameClosed -= DestroyLanternObjects;
    }

    private void DestroyLanternObjects()
    {
        // Code to destroy lanterns
    }
}
```

# Dialogue System Delegates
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