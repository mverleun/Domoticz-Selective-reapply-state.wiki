# Welcome

This is a `lua` script form Domoticz. It will not work as a standalone script and might require some settings to be changed inside Domoticz.

This script assumes that Domoticz is listening on port 8080 and tries to obtain detailed information about devices by calling the API at this port. This has to be allowed from within Domoticz.

## Installation

Simply create a new event script and copy/paste the lua content in there.

Modify the code  between lines 75 and 85 to match your setup. Line 75 contains the master device.

If you don't know these values please have a look at: <https://www.domoticz.com/wiki/Domoticz_API/JSON_URL%27s> where the API is explained.
Use `curl http://localhost/json.htm?type=devices&filter=all&used=true&order=Name` if you run Domoticz on a Raspberry Pi.