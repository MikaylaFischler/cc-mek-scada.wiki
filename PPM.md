# Protected Peripheral Manager

This system operates as an protected abstraction layer to CompterCraft peripherals, including devices such as modems, monitors, and reactors. Peripheral access is protected using Lua's [pcall](https://www.lua.org/pil/8.4.html) to prevent exceptions from crashing the main application. Such exceptions/errors are treated as "faults" and are reported. Fault states can be checked using automatically generated functions returned as part of a wrapped peripheral.

### Virtual Devices

Virtual devices can be "mounted" as placeholder, which are utilized by the RTU application when it can't find devices that it was configured to use.