Within the `\GBXTools\WorkshopTool\` directory exists `Archive.exe`. This is a command-line tool which can do various things with the compressed data files that store HWRM's moddable data.
1. Open any Command Line Interface (CLI) on your machine (such as the Command Prompt), and cd into `Archive.exe`'s location: 
```bash
cd C:\Program Files (x86)\Steam\steamapps\common\Homeworld\GBXTools\WorkshopTool
```
2. The files we're after are the `xxx.big` files located in `C:\Program Files (x86)\Steam\steamapps\common\Homeworld\HomeworldRM\Data`. I prefer to copy these into `Archive.exe`'s directory as it makes the commands much simpler. You can play around with it as you get more comfortable though. When modding, you only need to keep the files you actually want to change - do not bother to include any files you aren't modifying. That means if you want to make changes to a HW2 ship, you're *only* going to be interested in `HW2Ships.big`. I'll go forwards with this as an example.
3. Extract the contents of the big into a folder:
```bash
Archive.exe -a {{bigfile}} -e {{folderpath}}
```
Example:
```bash
Archive.exe -a HW2Ships.big -e my_mod
```
Repeat this step as necessary to add more data to your mod folder.  
4. At this point we should delete any files we're not interested in modifying. If I only cared about making ion frigates twice as fast, I could delete every other file except `my_mod\ship\hgn_ioncannonfrigate\hgn_ioncannonfrigate.ship` as this is the file I'll need to change.


Within the `\GBXTools\WorkshopTool\` directory exists `Archive.exe`. This is a command-line tool which can do various things with the compressed data files that store HWRM's moddable data.
1. Open any Command Line Interface (CLI) on your machine (such as the Command Prompt), and cd into `Archive.exe`'s location: 
```bash
cd C:\Program Files (x86)\Steam\steamapps\common\Homeworld\GBXTools\WorkshopTool
```
2. The files we're after are the `xxx.big` files located in `C:\Program Files (x86)\Steam\steamapps\common\Homeworld\HomeworldRM\Data`. I prefer to copy these into `Archive.exe`'s directory as it makes the commands much simpler. You can play around with it as you get more comfortable though. When modding, you only need to keep the files you actually want to change - do not bother to include any files you aren't modifying. That means if you want to make changes to a HW2 ship, you're *only* going to be interested in `HW2Ships.big`. I'll go forwards with this as an example.
3. Extract the contents of the big into a folder:
```bash
Archive.exe -a {{bigfile}} -e {{folderpath}}
```
Example:
```bash
Archive.exe -a HW2Ships.big -e my_mod
```
Repeat this step as necessary to add more data to your mod folder.  
4. At this point we should delete any files we're not interested in modifying. If I only cared about making ion frigates twice as fast, I could delete every other file except `my_mod\ship\hgn_ioncannonfrigate\hgn_ioncannonfrigate.ship` as this is the file I'll need to change.
5. test


Within the `\GBXTools\WorkshopTool\` directory exists `Archive.exe`. This is a command-line tool which can do various things with the compressed data files that store HWRM's moddable data.
1. Open any Command Line Interface (CLI) on your machine (such as the Command Prompt), and cd into `Archive.exe`'s location: 
```bash
cd C:\Program Files (x86)\Steam\steamapps\common\Homeworld\GBXTools\WorkshopTool
```
2. The files we're after are the `xxx.big` files located in `C:\Program Files (x86)\Steam\steamapps\common\Homeworld\HomeworldRM\Data`. I prefer to copy these into `Archive.exe`'s directory as it makes the commands much simpler. You can play around with it as you get more comfortable though. When modding, you only need to keep the files you actually want to change - do not bother to include any files you aren't modifying. That means if you want to make changes to a HW2 ship, you're *only* going to be interested in `HW2Ships.big`. I'll go forwards with this as an example.
3. Extract the contents of the big into a folder:
```bash
Archive.exe -a {{bigfile}} -e {{folderpath}}
```
Example:
```bash
Archive.exe -a HW2Ships.big -e my_mod
```
Repeat this step as necessary to add more data to your mod folder.  

4. At this point we should delete any files we're not interested in modifying. If I only cared about making ion frigates twice as fast, I could delete every other file except `my_mod\ship\hgn_ioncannonfrigate\hgn_ioncannonfrigate.ship` as this is the file I'll need to change.

