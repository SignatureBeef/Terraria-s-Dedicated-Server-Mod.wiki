The API class `Tools` contains generic functions you will use inside your plugin. For example it contains the common WriteLine method (which we urge you use) and even functions for finding players.

**Namespace location**: tdsm.api

### Functions
- [[WriteLine|API Class: Tools.WriteLine()]](string fmt, params object[] args)
- [[WriteLine|API Class: Tools.WriteLine()]]Exception e)
- [[SetWriteLineMethod|API Class: Tools.SetWriteLineMethod()]](Action<String, Object[]> method)
- [[NotifyAllPlayers|API Class: Tools.NotifyAllPlayers()]](string message, Color color, bool writeToConsole = true)
- [[NotifyAllOps|API Class: Tools.NotifyAllOps()]](string message, bool writeToConsole = true)
- [[GetPlayerByName|API Class: Tools.GetPlayerByName()]](string name)
- [[ActiveNPCCount|API Class: Tools.ActiveNPCCount()]]()
- [[IsValidLocation|API Class: Tools.IsValidLocation()]](Vector2 point, bool defaultResist = true)
- [[FindPlayerByPart|API Class: Tools.FindPlayerByPart()]]FindPlayerByPart(string partName, bool ignoreCase = true)
- [[TryGetFirstOnlinePlayer|API Class: Tools.TryGetFirstOnlinePlayer()]](out Player player)
- [[IsNPCSummoned|API Class: Tools.IsNPCSummoned()]](int type)
- [[IsNPCSummoned|API Class: Tools.IsNPCSummoned()]](string name)
- [[TryFindNPCByName|API Class: Tools.TryFindNPCByName()]](string name, out int id)

### Properties
- [[AvailableNPCSlots|API Class: Tools.AvailableNPCSlots]]
- [[UsedNPCSlots|API Class: Tools.UsedNPCSlots]]
- [[AvailableItemSlots|API Class: Tools.AvailableItemSlots]]
- [[UsedItemSlots|API Class: Tools.UsedItemSlots]]
- [[RuntimePlatform|API Class: Tools.RuntimePlatform]]