# Basic dtf Commands
This section describes each of the dtf core commands, with example usages.

### archive
Create an archive of your dtf project.

_Sub-commands:_
* **create [archive_name]** - Creates the archive (name is optional).

_Example Commands:_

    analyst$ dtf archive create LG_G2_4.4.4.zip

### client
Manage the dtf client for your project. Source for the dtf client can be found [here](https://github.com/jakev/dtfClient).

_Sub-commands:_
* **install** - Install the dtf client.
* **status** - Print the install status of the client.
* **remove** - Uninstall the dtf client.

### help
Prints the dtf usage information.

### init
Initialize a dtf project.  Information about project creation can be found [here] (https://www.thecobraden.com/projects/dtf/start.html).

_Example Commands:_

    analyst$ dtf init
	
### local
Prints all local modules for a project. Local modules should be in the "local_modules/" directory of your project. Information about modules can be found [here] (x).

_Example Commands:_

    analyst$ dtf local
	
### modules
List all installed modules. Information about modules can be found [here] (x).

_Example Commands:_

    analyst$ dtf modules
	
## pm
Interact with the dtf package manager.  Additional information about installing and managing content can be found [here] (https://github.com/jakev/dtf/wiki/Installing-and-Managing-Content).

_Sub-commands:_
* **delete** - Delete a single item from dtf database.
* **install** - Install an item to the dtf database.
* **list** - List details about installed content.
* **purge** - Remove all installed content, and reset dtf database.

_Example Commands:_

    analyst$ dtf pm list -v modules
    analyst$ dtf pm install --zip new_modules.zip
    analyst$ dtf pm install --single module --name mymodule --auto --force
    analyst# dtf pm delete --type module --name mymodule
    analyst# dtf pm purge
	
### prop
Manage properties for the current project.

_Sub-commands:_
* **get** - Get a property.
* **set** - Set a property.
* **del** - Delete a property.
* **dump** - Dump app properties for current project.
* **test** - Test if a value is set (returns 1 for set, 0 for not).

_Example Commands:_

    analyst$ dtf prop set Info sdk 19
    analyst$ dtf prop get Info sdk
    19
    analyst$ dtf prop del Info sdk
	
### reset
Resets the project and remove the current configuration. Irreversible.

_Example Commands:_

    analyst$ dtf reset
	
### shell
Obtain a shell (using adb) on the project device.  This is useful when multiple devices are connected.

_Example Commands:_

    analyst$ dtf shell
    device# whoami
    root
	
### status
Get the status of the device (connected or not).

_Example Commands:_

    analyst$ dtf status
    
    Status: Not Connected
    Serial Number: emulator-5554
	