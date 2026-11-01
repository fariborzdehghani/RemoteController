# Hardware programming

This project's only permitted ST-Link programmer has serial number
`4400140005000036384D534E`.

- Use the repository's `openocd.cfg` for every OpenOCD programming or debugging
  command, for example `openocd -f openocd.cfg ...`. VS Code already uses this file.
- With STM32CubeProgrammer CLI, include
  `-c port=SWD sn=4400140005000036384D534E` in every target connection.
- With ST-LINK GDB server, include
  `--serial-number 4400140005000036384D534E`.
- Never select a programmer automatically or by probe index, override the pinned
  serial, or fall back to another probe. If this programmer is unavailable, stop
  and report it.
- Change the assigned programmer only when the user explicitly requests it.
