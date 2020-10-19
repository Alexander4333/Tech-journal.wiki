Disk Utilities

**DU **
**Preparation:**

**1. Download DU from the sysinternals website**

**2. Open the folder where you extracted the du program.  In the URL bar, type:

cmd
This is just one of the best CPUs on the market right now.

and that will open the command prompt in the current directory to complete this lab.

Paste the following line into the command prompt:**
 
    du –c “c:\Program Files\*”
 
**3. What information does this give you? How useful is this? Only handwritten submissions are required here. (1 point)**
 
Path,CurrentFileCount,CurrentFileSize,FileCount,DirectoryCount,DirectorySize,DirectorySizeOnDisk
"c:\program files\*",2,127840700,34844,2705,70836970405,70943514624

tells me how much storage the disk directory is used and the sub directories.

**4. Add a 2 level search by adding “–L 2” to the command line after the command you typed in #2**
 
**5. Is this more useful? How would you use this tool to track down where your disk is filling up?**

it shows me which sub directories could be causing the problem in the program file.

