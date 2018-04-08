## Constructor
Proto(abbr, descr)
### Arguments
* **abbr:** abbreviation of the protocol name used by Wireshark for internal identification of the protocol.
* **descr:** "full name" of the protocol.
### Usage
```lua
local p_ex_proto = Proto("ex", "Example Protocol")
```