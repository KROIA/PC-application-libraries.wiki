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
`Config myConfig("myConfigFile.txt");`
***
# ~Config();
## Description
* Destructor
## Syntax  
`delete &myConfig;`
***
# bool load();
## Description
* Reads the config file.
* Returns the state fo reading in:  
  Returns **0** no error occurred.  
  Returns **1** can't open or find the file.
## Syntax  
`myConfig.load();`
***
# bool save();
## Description
* Saves the config file.
* Returns the state of saving.  
  Returns **0** no error occured.  
  Returns **1** can't save the file.
## Syntax  
`myConfig.save();`
***
# std::string parameter(std::string paramName);
## Description
* Returns the parameter value of **paramName** in the config file.
* Returns **"noParam"** if the **paramName** isn't defined in the config file.
## Syntax  
`std::string name = myConfig.parameter("name");`
***
# void parameter(std::string paramName, std::string value);
## Description
* Stores the **value** under the parameter **paramName**.
* If there is already a parameter with the same name, the value of it will be overwritten.
## Syntax  
`myConfig.parameter("name","peter");`
***
# std::vector<std::string> text();
## Description
* Returns the filebuffer.
* Each element in the vector is one row.
## Syntax  
`std::vector<std::string> fileBuffer = myConfig.text();`
***
# std::string noparam();
## Description
* returns **"noParam"**.
## Syntax  
`std::string noParameter = myConfig.noparam();`