# dtf Notes
The early commits of dtf v1.3 will be pushed soon.  This page is for me to help with upgrading all content to support new 1.3.

##v1.2 --> v1.3 Changes
* dtf is now mostly python, instead of Bash.
* `logcat` and `module` are no longer built in commands. `logcat` was worthless, and `module` was redundant of `pm list modules`.
* v1.3 has an install_dependencies.sh script, which helps to configure your environment.  Support is for Ubuntu 14 and 15.
* Installation is now controlled with python's SetupTools (sudo python setup.py install).
* Python modules are now more structured.

### Project File Structure
The file structure is completely different.  $PATH additions are no longer required (yay). 
dtf - The main launcher
src/
   dtf/ - All the new python code
templates/ - Template files that get generated during installation

### Installed Structure
/usr/local/bin/dtf - the copied launcher
/usr/local/lib/python2.x/dist-packages/dtf/ - Copied programming APIs, included content.
~/.dtf/ - Installed content, main.db

### Exposed APIs (Python)
import dtf.adb - ADB interface (similar to v1.2's pydtf/dtfadb)
import dtf.constants - versions, etc. (some parts of v1.2's pydtf/dtfcore)
import dtf.globals - global parameters (similar to v1.2's pydtf/dtfglobals)
import dtf.included. - Included tools interface (some parts of v1.2's pydtf/dtfcore)
                aapt,apktool,etc
import dtf.module - Module interface. Extend this to make python modules (new to v1.3)
import dtf.logging - logging capabilities (similar to v1.2's pydtf/dtflog)
import dtf.properties - property subsystem (similar to v1.2's pydtf/dtfconfig)


