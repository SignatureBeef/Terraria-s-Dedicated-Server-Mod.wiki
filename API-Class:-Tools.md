The API class `Tools` contains generic functions you will use inside your plugin. For example it contains the common WriteLine method (which we urge you use) and even functions for finding players.

**Namespace location**: tdsm.api

### Functions
- [[ActiveNPCCount|API Class: Tools.ActiveNPCCount()]]()
- [[FindPlayerByPart|API Class: Tools.FindPlayerByPart()]]FindPlayerByPart(string partName, bool ignoreCase = true)
- [[GetPlayerByName|API Class: Tools.GetPlayerByName()]](string name)
- [[IsNPCSummoned|API Class: Tools.IsNPCSummoned()]](int type)
- [[IsNPCSummoned|API Class: Tools.IsNPCSummoned()]](string name)
- [[IsValidLocation|API Class: Tools.IsValidLocation()]](Vector2 point, bool defaultResist = true)
- [[NotifyAllOps|API Class: Tools.NotifyAllOps()]](string message, bool writeToConsole = true)
- [[NotifyAllPlayers|API Class: Tools.NotifyAllPlayers()]](string message, Color color, bool writeToConsole = true)
- [[SetWriteLineMethod|API Class: Tools.SetWriteLineMethod()]](Action<String, Object[]> method)
- [[TryFindNPCByName|API Class: Tools.TryFindNPCByName()]](string name, out int id)
- [[TryGetFirstOnlinePlayer|API Class: Tools.TryGetFirstOnlinePlayer()]](out Player player)
- [[WriteLine|API Class: Tools.WriteLine()]](string fmt, params object[] args)
- [[WriteLine|API Class: Tools.WriteLine()]]Exception e)

### Properties
- [[AvailableItemSlots|API Class: Tools.AvailableItemSlots]]
- [[AvailableNPCSlots|API Class: Tools.AvailableNPCSlots]]
- [[RuntimePlatform|API Class: Tools.RuntimePlatform]]
- [[UsedItemSlots|API Class: Tools.UsedItemSlots]]
- [[UsedNPCSlots|API Class: Tools.UsedNPCSlots]]