# Functions
* Config(std::string _fileName);
* ~Config();
* bool load();
* bool save();
* std::string parameter(std::string paramName);
* void parameter(std::string paramName, std::string value);
* std::vector<std::string> text();
* std::string noparam();
***
***
# Config(std::string _fileName);
## Description
* Constructor
* Needs the filename
## Syntax
* `Config myConfig("myConfigFile.txt");`

