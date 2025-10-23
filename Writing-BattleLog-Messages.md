# Writing Messages to the Battle Log
The `BattleLogManager` is what handles everything related to showing messages in the battle log. You can access the following methods by using the `BattleLogManager.Instance` accessor. 

### Methods
- `QueueMessage(Actor, Actor, string)`
   - Queues a message to be displayed in the battle log. Any `[actor]` and `[target]` placeholders in the `message` will be replaced with `self.Name` and `target.Name`, respectively.

- `QueueMessage(string)`
   - Queues a message to be displayed in the battle log without any placeholder logic.

- `ShowMessage(string)`
   - Immediately shows a message in the battle log, bypassing the queue.

- `ClearAndShowMessage(string)`
   - Clears and then immediately shows a message in the battle log, bypassing and emptying the queue.

- `ClearAndShowMessage(Actor, Actor, string)`
   - Clears and then immediately shows a message in the battle log, bypassing and emptying the queue. Any `[actor]` and `[target]` placeholders in the `message` will be replaced with `self.Name` and `target.Name`, respectively.

- `ClearBattleLog()`
   - Clears the battle log and the queue.