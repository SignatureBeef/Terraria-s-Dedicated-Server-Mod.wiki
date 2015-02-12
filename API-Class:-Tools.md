The API class `Tools` contains generic functions you will use inside your plugin. For example it contains the common WriteLine method (which we urge you use) and even functions for finding players.

**Namespace location**: tdsm.api

### Functions
- [[WriteLine|API Class: Tools.WriteLine()]](string fmt, params object[] args)
- [[WriteLine|API Class: Tools.WriteLine()]]Exception e)
- SetWriteLineMethod(Action<String, Object[]> method)
- [[NotifyAllPlayers|API Class: Tools.NotifyAllPlayers()]](string message, Color color, bool writeToConsole = true)
- [[NotifyAllOps|API Class: Tools.NotifyAllOps()]](string message, bool writeToConsole = true)
- [[GetPlayerByName|API Class: Tools.GetPlayerByName()]](string name)
- [[ActiveNPCCount|API Class: Tools.ActiveNPCCount()]]()
- IsValidLocation(Vector2 point, bool defaultResist = true)
- List<Player> FindPlayerByPart(string partName, bool ignoreCase = true)
- TryGetFirstOnlinePlayer(out Player player)
- IsNPCSummoned(int type)
- IsNPCSummoned(string name)
- TryFindNPCByName(string name, out int id)
- AvailableNPCSlots
- UsedNPCSlots
- AvailableItemSlots
- UsedItemSlots
- RuntimePlatform