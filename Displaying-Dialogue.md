# Displaying Dialogue
The `DialogueManager` handles showing in-battle dialogue. You can access the following methods by using the `DialogueManager.Instance` accessor. For all methods below, you can use the `@` symbol anywhere in the message to trigger a pause and require user input for the dialogue to continue.

### Important Methods

- `Task WaitForDialogue()`
   - Waits for the dialogue queue to empty. **This must be called after you are finished queueing dialogue or else the battle will continue with dialogue still on screen!**

### Methods
- `void QueueMessage(string)`
   - Queues a new `message` to be displayed in the dialogue box.

- `void QueueMessage(Enemy, string)`
   - Queues a new `message` to be displayed in the dialogue box, with an `Enemy.Name` to show as the `speaker`.

- `void QueueMessage(string, Vector2, string)`
   - Queues a new `message` to be displayed in the dialogue box, with a custom `speaker`. The `speakerPos` is the screen position of the `speaker`. If you are targeting an enemy, the `Enemy.CenterPoint` is an easy way to fill the argument.

### Example
```
DialogueManager.Instance.QueueMessage("Hello! This is a dialogue box!");
DialogueManager.Instance.QueueMessage("This message makes you press a button...@ for it to continue!");
await DialogueManager.Instance.WaitForDialogue();