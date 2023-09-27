# Making plugins for Dynamite
Making plugins is very simple and you have 2 options:
## Using scripting languages (JavaScript, Lua) - for simpler plugins

### JavaScript
The javascript plugin api supports most of ES6
**Global Variables**
`server`
- `close` (function) - closes the server
- `logger` (object)
-- `info` (function<format: string, ...any>) - print something to the console with this format `[<DATE> INFO]:`
-- `debug` (function<format: string, ...any>) - print something to the console with this format `[<DATE> DEBUG]:`. If the server isn't running with the -debug argument, the text will not be shown
-- `error` (function<format: string, ...any>) - print something to the console with this format `[<DATE> ERROR]:`
-- `warn` (function<format: string, ...any>) - print something to the console with this format `[<DATE> WARN]:`
-- `print` (function<format: string, ...any>) - print something to the console
- `commands` (object)
-- `register` (function<Command>) - register (override) a command
-- `delete` (function<name: string>) - delete a command
-- `get` (function<name: string>:Command) - get a command with the specified name
-- `getAll` (function:Command[]) - get all commands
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