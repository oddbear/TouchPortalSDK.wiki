TODO: ...

A plugin connects to port 12136 to communicate with TouchPortal.

From version 2.3 of TouchPortal, the messages can be UTF8 (without BOM / UTF8 Identifier).

A message must end with a line shift to indicate that it's finished.

The Android or iOS device will by default use port 12134 (device to PC) and 12135 (PC to device).
