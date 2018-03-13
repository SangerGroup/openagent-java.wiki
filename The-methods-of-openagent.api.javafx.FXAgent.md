Note: This documentation is incomplete and does not list all methods.

`show()`: Shows the `FXAgent`.

`show(Callback afterShow)`: Shows the `FXAgent`, and executes the given `Callback` afterward.

Note that the `show` and `show(Callback)` methods don't have to be called to show the character when extending `AgentApplication`.

`isShown()`: Returns a boolean indicating whether the `FXAgent` is onscreen or not.

`hide()`: Hides the `FXAgent`.

`say(String message)`: Makes the `FXAgent` speak the given text. Calling this method is equivalent to calling `say(message, message, () -> {})`.

`say(String message, String bubbleText, Callback)`: Speaks the first `String` with the second `String` as the text in the speech bubble, and executes the given `Callback` after the text has been spoken.

`animate(String)`: Makes the `FXAgent` play the given animation. [[Check here|Animations for the Peedy character]] for a list of animations for the Peedy character.

