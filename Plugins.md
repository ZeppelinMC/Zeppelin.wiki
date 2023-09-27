# Making plugins for Dynamite
Making plugins is very simple and you have 2 options:
## Using scripting languages (JavaScript, Lua) - for simpler plugins

### JavaScript
The javascript plugin api supports most of ES6

**Global Variables**


`server.close` (function) - closes the server


`server.logger.info` (function<format: string, ...any>) - print something to the console with this format `[<DATE> INFO]:`

`server.logger.debug` (function<format: string, ...any>) - print something to the console with this format `[<DATE> DEBUG]:`. If the server isn't running with the -debug argument, the text will not be shown

`server.logger.error` (function<format: string, ...any>) - print something to the console with this format `[<DATE> ERROR]:`

`server.logger.warn` (function<format: string, ...any>) - print something to the console with this format `[<DATE> WARN]:`

`server.logger.print` (function<format: string, ...any>) - print something to the console


`server.commands.register` (function<Command>) - register (override) a command

`server.commands.delete` (function<name: string>) - delete a command

`server.commands.get` (function<name: string>:Command) - get a command with the specified name

`server.commands.getAll` (function:Command[]) - get all commands



`Plugin` (function<PluginData>) - register the plugin

**Plugin Example**:
```js
Plugin({
  identifier: "com.oq.myplugin",
  onLoad: () => {
    server.logger.info("MYPLUGIN!!!!!!!!!!!!!!!!!!!!!!!!!!");
    server.logger.warn("This plugin might be too cool for your server");
    server.logger.error("Failed to find who asked");
    server.logger.debug("Loading commands!!!!");
    server.logger.print("Regular print.");
    server.commands.register({
      name: "command",
      execute: (ctx) => {
        ctx.Reply("hi");
      },
    });
  },
});
```