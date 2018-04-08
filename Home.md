# What does it do?
It simply exposes the [Wireshark Lua API](https://www.wireshark.org/docs/wsdg_html_chunked/wsluarm_modules.html) ([or here](https://wiki.wireshark.org/LuaAPI)) and attempts to reproduce its behavior. As a result, your script becomes "self sufficient" and you can execute it directly and without Wireshark. If you provide it with some data, it will print a text version of the dissection tree along with the payload in hexadecimal format. **Now you can make changes to your dissector and see the effects immediately without leaving your Lua IDE!**

# How to use it?
## Requirements
* You have a Lua interpreter 5.2 or above 
* You have a dissector and data to test it (hex string or pcap file)
* You have a Lua debugger (I like [ZeroBrane Studio](https://studio.zerobrane.com/)) [only a requirement for step by step debugging]
  
Note that WireBait does not interact at all with Wireshark.

<a name="quick_start"/>

## Quick start
Getting started takes less than a minute:
  1. Add **wirebait.lua** somewhere in your Lua path
  2. Add the following snippet of code on top of the script you want to run/debug:
```lua
    if disable_lua == nil and not _WIREBAIT_ON_ then
      local wirebait = require("wirebait");
      local dissector_tester = wirebait.plugin_tester.new({only_show_dissected_packets=true});
      dissector_tester:dissectPcap("path_to_your_pcap_file.pcap");  --dissecting data from a pcap file
      dissector_tester:dissectHexData("72ABE636AFC86572");	    --dissecting data from a hex string	
      return
    end
```
  3. Edit the code snippet to have your dissector read the *hexadecimal data* **and/or** *pcap file* of your choice
  4. Execute your dissector script. Enjoy :smiley:

# Wirebait Documentation
## The *UInt64* class
 (not documented yet)

## The *Int64* class
 (not documented yet)

## The *Proto* class
 (not documented yet)

## The *ProtoField* class
 (not documented yet)

## The *treeitem* class
 (not documented yet)

## The *packet* class
 (not documented yet)

## The *pcap_reader* class
 (not documented yet)

## The *plugin_tester* class
 (not documented yet)


