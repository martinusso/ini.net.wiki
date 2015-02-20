The utility allows writing in INI file various types of data:

* Write String: `public bool WriteString(string section, string key, string value)`
* Write Boolean: `public bool WriteBoolean(string section, string key, bool value)`
* Write Decimal: `public bool WriteDecimal(string section, string key, decimal value)`
* Write Double: `public bool WriteDouble(string section, string key, double value)`
* Write Float: `public bool WriteFloat(string section, string key, float value)`
* Write Integer: `public bool WriteInteger(string section, string key, int value)`
* Write DateTime: `public bool WriteDateTime(string section, string key, DateTime value)`
* Write Date: `public bool WriteDate(string section, string key, DateTime value)`

## Example

```cs
// using Ini.Net;

var iniFile = new IniFile("account.ini");

string name= "Breno Martinusso";
iniFile.WriteString("Account", "Name", name);

bool isBrazilian = true;
iniFile.WriteBoolean("Account", "Brazilian", isBrazilian);

bool age = 30;
iniFile.WriteInteger("Account", "Age", age);
```