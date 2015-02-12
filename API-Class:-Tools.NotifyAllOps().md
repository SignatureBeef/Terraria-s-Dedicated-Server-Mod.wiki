## Summary
Notifies all Operators on the server with a message displayed in the chat window.
## Arguments
void NotifyAllOps(string message, bool writeToConsole = true)
## Example(s)
Write "Hello World!" in chat window and also write it in the console. Note, this does not allow color changes to the text like NotifyAllPlayers.    
**Lua**
```lua
Tools.NotifyAllPlayers("Hello World!", true)
```
