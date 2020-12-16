<pre>
:TKT
set /p TKTNUM=What is the ticket number for this report? (e.g. 0001):
ECHO You entered: "%TKTNUM%"
set /p CHKTKT=Is this correct? (y/n)
If /i "%CHKTKT%"=="n" goto :TKT
cls


:USR
set /p USRNAME=Enter the userID authenticated at the time of the incident (e.g. bmookie):
ECHO You entered: "%USRNAME%"
set /p USR=Is this correct? (y/n)
If /i "%USR%"=="n" goto :USR
cls

 
REM Create location to save results
mkdir %TKTNUM%-%COMPUTERNAME%-Results
set resultsDir=%TKTNUM%-%COMPUTERNAME%-Results

REM Run commands to collect system information.
echo "Collecting Running Processes"
tasklist /svc /FO CSV > "%resultsDir%\tasklist.csv"

echo "Collecting network statistics"
netstat -an > "%resultsDir%\netstat.txt"

echo "Collecting process list"
\sysinternal\pslist  > "%resultsDir%\pslist.txt"

echo "Collecting process info"
\sysinternal\psinfo -h -s  > "%resultsDir%\psinfo.txt"

echo "Collecting browsing history"
\tools\BrowsingHistoryView.exe /stext "%resultsDir%\browsing_histoy.txt"

echo "Collecting ports"
\tools\cports.exe /stext "%resultsDir%\cports.txt"

echo "Collecting open files"
\tools\OpenedFilesView.exe /stext "%resultsDir%\OpenedFilesView.txt"

echo "Collecting Prefetch"
\tools\WinPrefetchView.exe /stext "%resultsDir%\prefetch.txt"

echo "Collecting USB"
\tools\USBDeview.exe /stext "%resultsDir%\USB.txt"
</pre>