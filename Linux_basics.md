# How To Find Out My Linux Distribution Name and Version
cat /proc/version
# check free space 
du ./* | sort -nr | cut -f2- | xargs du -hs | more
ls -S -l | more
du -sh <DIRECTORY>     <---- only size of the directory with subdirectories
# something to delete (eg. all trace files older than 5 days)
find ./ -type f -name '*.trc' -mtime +5 -exec rm -f {} \;
# last reboot
last reboot
# AWK replace in file.txt from line 100 to line 200
awk 'NR>=100 && NR<=200{sub("<PATTREN>","<NEWSTRING>")} 1' file.txt > tmp && mv tmp file.txt
