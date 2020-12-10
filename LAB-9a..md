<pre>

C:\>REM Create location to save results

C:\>mkdir 00011-DESKTOP-L4Q93NJ-Results

C:\>set resultsDir=00011-DESKTOP-L4Q93NJ-Results

C:\>REM Run commands to collect system information.

C:\>echo "Collecting Running Processes"
"Collecting Running Processes"

C:\>tasklist /svc /FO CSV  1>"00011-DESKTOP-L4Q93NJ-Results\tasklist.csv"

C:\>echo "Collecting network statistics"
"Collecting network statistics"

C:\>netstat -an  1>"00011-DESKTOP-L4Q93NJ-Results\netstat.txt"

C:\>echo "Collecting process list"
"Collecting process list"

C:\>\sysinternal\pslist   1>"00011-DESKTOP-L4Q93NJ-Results\pslist.txt"

PsList v1.4 - Process information lister
Copyright (C) 2000-2016 Mark Russinovich
Sysinternals - www.sysinternals.com


C:\>echo "Collecting process info"
"Collecting process info"

C:\>\sysinternal\psinfo   1>"00011-DESKTOP-L4Q93NJ-Results\psinfo.txt"

PsInfo v1.78 - Local and remote system information viewer
Copyright (C) 2001-2016 Mark Russinovich
Sysinternals - www.sysinternals.com

Querying information for DESKTOP-L4Q93NJ...
C:\>echo "Collecting browsing history"
"Collecting browsing history"

C:\>\tools\BrowsingHistoryView.exe /stext "00011-DESKTOP-L4Q93NJ-Results\browsing_histoy.txt"

C:\>echo "Collecting ports"
"Collecting ports"

C:\>\tools\cports.exe /stext "00011-DESKTOP-L4Q93NJ-Results\cports.txt"

C:\>echo "Collecting open files"
"Collecting open files"

C:\>\tools\OpenedFilesView.exe /stext "00011-DESKTOP-L4Q93NJ-Results\OpenedFilesView.txt"

C:\>echo "Collecting Prefetch"
"Collecting Prefetch"

C:\>\tools\WinPrefetchView.exe /stext "00011-DESKTOP-L4Q93NJ-Results\prefetch.txt"

C:\>echo "Collecting USB"
"Collecting USB"

C:\>\tools\USBDeview.exe /stext "00011-DESKTOP-L4Q93NJ-Results\USB.txt"
C:\>y
'y' is not recognized as an internal or external command,
operable program or batch file.

</pre>