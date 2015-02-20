The Ini.Net provides methods for reading various data types in INI files. They are:

* Read String: `public string ReadString(string section, string key)`
* Read Boolean: `public bool ReadBoolean(string section, string key)`
* Read Decimal: `public decimal ReadDecimal(string section, string key)`
* Read Double: `public double ReadDouble(string section, string key)`
* Read Float (Single): `public float ReadFloat(string section, string key)`
* Read Integer: `public int ReadInteger(string section, string key)`
* Read DateTime: `public DateTime ReadDateTime(string section, string key)`
* Read Date: `public DateTime ReadDate(string section, string key)`

## Example

Let’s take an example INI file.

```
[Company]
Name=Ini.Net Corporation, Inc
Type=Public
Employees=123
Founded=1989/12/31
Revenue=1.1234
```

Below is a C# example piece of code that describes how to read the values from the INI file from the file above:

```cs
using Ini.Net;

var iniFile = new IniFile("config_filename.ini");

string companyName = iniFile.ReadString("Company", "Name");
string companyType = iniFile.ReadString("Company", "Type");
int companyEmployees = iniFile.ReadInteger("Company", "Employees");
DateTime companyFounded = iniFile.ReadDate("Company", "Founded");
float companyRevenue = iniFile.ReadFloat("Company", "Revenue");
