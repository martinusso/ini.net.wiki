# Features available

## Delete
* Delete Key: `public void DeleteKey(string section, string key)`
* Delete Section: `public void DeleteSection(string section)`

## Read
See [[Reading values|reading-values]] for details.

## Write
See [[Writing values|writing-values]] for details.

## Others
* Checks if the Key exists: `public bool KeyExists(string section, string key)`
* Checks if the Section exists: `public bool SectionExists(string section)`
* Read Section: `public IDictionary<string, string> ReadSection(string section)`
