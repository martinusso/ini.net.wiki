Welcome to the Ini.Net wiki!

Ini.Net is a simple .NET library for managing INI files.

# Getting Started

## A Simple Example

Let’s take an example INI file.

```
[Company]
Name=Ini Corporation, Inc
Type=Public
Employees=12,345
```

Below is a C# example piece of code that describes how to read the values from the INI file from the file above:

```cs
using Ini.Net;

IniFile iniFile = new IniFile("config_filename.ini");

string companyName = iniFile.ReadString("Company", "Name");
string companyType = iniFile.ReadString("Company", "Type");
int companyEmployees = iniFile.ReadInteger("Company", "Employees");
```

And now we will to write some values in the INI file:

```cs
string companyWebsite = "www.ini.net";
iniFile.WriteString("Company", "Website", companyWebsite);

bool isMultinational = false;
iniFile.WriteBoolean("Company", "Multinational", isMultinational);
```