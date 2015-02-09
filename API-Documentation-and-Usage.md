# TDSM API Documentation and Usage
This page will help you understand how to use the API provided by TDSM.

There are two types of plugins that you can program for TDSM, one being the native C# plugin and the other being LUA which is implemented using [NLua](https://github.com/NLua/NLua). 


The essential parts common between the two types are the Plugin Details and the Hooks/Events. The Plugin Details contain it's name, supported TDSM build and who it's created by. Here's the exact list you need to populate in your constructor:
* Name - String value
* Version - String value
* TDSMBuild - Integral value
* Author - String value
* Description - String value

**C# Example**
```C#
pubic MyPlugin()
{
    this.TDSMBuild = 1;
    this.Version = "1";
    this.Author = "TDSM";
    this.Name = "Simple name";
    this.Description = "This plugin does these awesome things!";
}
```
**LUA Example**
```LUA
function MyPlugin.create()
    local plg = {}
    setmetatable(plg, MyPlugin)
	
    --Set the details (TDSM requires this)
    plg.TDSMBuild = 1
    plg.Version = "1"
    plg.Author = "TDSM"
    plg.Name = "Simple name"
    plg.Description = "This plugin does these awesome things!"

    return plg
end
```
### Hooks
Hooks allow you to hook into server events such as player chat, server state changes or even when the patcher is applying changes.

###  Implementing a hook
Implementing a hook requires you to specify a function which takes two reference arguments; the first of HookContext and the second of the specific event argument.

For a demonstration here shows the event where the user has just joined the server

**C# Example**
```C#
[Hook(HookOrder.NORMAL)]
void MyFunctionNameThatDoesntMatter(ref HookContext ctx, ref HookArgs.PlayerEnteredGame args)
{
    //Your implementation here
}
```
**LUA Example**
```LUA

function MyPlugin:Initialized()
    --Register hooks
    export.Hooks = {}
    export.Hooks.PlayerEnteredGame = --This must be the event as per TDSMs API.
    {
        Call = export.MyFunctionNameThatDoesntMatter,
        Priority = HookOrder.NORMAL --Normal is default and is here for demonstration purposes.
    }
end

function MyPlugin:MyFunctionNameThatDoesntMatter(ctx, args)
    --Your implementation here
    return ctx
end
```
As you can see the Hook attribute in C# is used to register the event, whereas in LUA you must manually register it inside the plugin's Initialized function.