## 1. ToggleLoadingScreen

#### Declaration

`public static Action ToggleLoadingScreen;`

#### Usage

Invoke it once when a loading screen is required, and again when loading is done.

#### Syntax

`Wrapper.Events.ToggleLoadingScreen?.Invoke();`

## 2. MinigameClosed

#### Declaration

`public static Action MinigameClosed;`

#### Usage

* This is a special case. It's not meant to be invoked, but instead listened for.
* This delegate is invoked by the GameManager whenever a minigame is closed (when the player presses the back button to go back to the map screen). The intended use is to listen for it and clean up any objects or states related to your minigames.

#### Syntax

* In any class, we can subscribe to a delegate by typing:
  * `Wrapper.Events.MinigameClosed += <your callback function's name>`
    * Note the **+=** operator used.
  * The call back function specified will run whenever this delegate is invoked.
* It's very important that we also unsubscribe from a delegate for when the class is destroyed by typing:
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