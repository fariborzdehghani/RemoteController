# Hardware programming

Any connected ST-Link programmer may be used; automatic probe selection is allowed.

- Use the repository's `openocd.cfg` for every OpenOCD programming or debugging
  command, for example `openocd -f openocd.cfg ...`. VS Code already uses this file.
- With STM32CubeProgrammer CLI, use `-c port=SWD` for target connections.
- No fixed serial number is required for OpenOCD, STM32CubeProgrammer CLI, or
  ST-LINK GDB server.
