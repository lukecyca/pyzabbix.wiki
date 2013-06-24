# PyZabbix

**PyZabbix** is a Python module for working with the [Zabbix API](http://www.zabbix.com/documentation/1.8/api).

## Requirements
* Tested against Zabbix 2.0

## Getting Started

Install PyZabbix using pip:

```bash
$ pip install pyzabbix
```

You can now import and use pyzabbix like so:

```python
from pyzabbix import ZabbixAPI

zapi = ZabbixAPI("http://zabbixserver.example.com")
zapi.login("zabbix user", "zabbix pass")
print "Connected to Zabbix API Version %s" % zapi.api_version()

for h in zapi.host.get(extendoutput=True):
    print h['hostid']
```

Refer to the [Zabbix API Documentation](https://www.zabbix.com/documentation/2.0/manual/appendix/api/api) and the [PyZabbix Examples](https://github.com/lukecyca/pyzabbix/tree/master/examples) for more information.

## HTTP Auth
If your server requires HTTP Auth, you can provide a configured [requests Session](http://docs.python-requests.org/en/latest/user/advanced/#session-objects) object.

```python
from pyzabbix import ZabbixAPI
from requests import Session

s = Session()
s.auth = ("http user", "http password")

zapi = ZabbixAPI("http://zabbixserver.example.com", s)
```

## License
LGPL 2.1   http://www.gnu.org/licenses/old-licenses/lgpl-2.1.html

Zabbix API Python Library.

Original Ruby Library is Copyright (C) 2009 Andrew Nelson nelsonab(at)red-tux(dot)net

Original Python Library is Copyright (C) 2009 Brett Lentz brett.lentz(at)gmail(dot)com

This library is free software; you can redistribute it and/or
modify it under the terms of the GNU Lesser General Public
License as published by the Free Software Foundation; either
version 2.1 of the License, or (at your option) any later version.

This library is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
Lesser General Public License for more details.

You should have received a copy of the GNU Lesser General Public
License along with this library; if not, write to the Free Software
Foundation, Inc., 51 Franklin Street, Fifth Floor, Boston, MA  02110-1301  USA