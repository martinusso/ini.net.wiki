# Features available

## Delete
* Delete Key: `public void DeleteKey(string section, string key)`
* Delete Section: `public void DeleteSection(string section)`

## Read
* Read String: `public string ReadString(string section, string key)`
* Read Boolean: `public bool ReadBoolean(string section, string key)`
* Read Decimal: `public decimal ReadDecimal(string section, string key)`
* Read Double: `public double ReadDouble(string section, string key)`
* Read Float (Single): `public float ReadFloat(string section, string key)`
* Read Integer: `public int ReadInteger(string section, string key)`
* Read DateTime: `public DateTime ReadDateTime(string section, string key)`
* Read Date: `public DateTime ReadDate(string section, string key)`
* Read Section: `public IDictionary<string, string> ReadSection(string section)`

## Write
* Write String: `public bool WriteString(string section, string key, string value)`
* Write Boolean: `public bool WriteBoolean(string section, string key, bool value)`
* Write Decimal: `public bool WriteDecimal(string section, string key, decimal value)`
* Write Double: `public bool WriteDouble(string section, string key, double value)`
* Write Float: `public bool WriteFloat(string section, string key, float value)`
* Write Integer: `public bool WriteInteger(string section, string key, int value)`
* Write DateTime: `public bool WriteDateTime(string section, string key, DateTime value)`
* Write Date: `public bool WriteDate(string section, string key, DateTime value)`

## Exists
* Checks if the Key exists: `public bool KeyExists(string section, string key)`
* Checks if the Section exists: `public bool SectionExists(string section)`
