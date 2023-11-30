# How To Find Out My Linux Distribution Name and Version
cat /proc/version
# check free space 
<nowiki>du ./* | sort -nr | cut -f2- | xargs du -hs | more</nowiki><br>
ls -S -l | more<br>
du -sh <DIRECTORY>     <---- only size of the directory with subdirectories
# something to delete (eg. all trace files older than 5 days)
<nowiki>find ./ -type f -name '*.trc' -mtime +5 -exec rm -f {} \;</nowiki>
# last reboot
last reboot
# AWK replace in file.txt from line 100 to line 200
<nowiki>awk 'NR>=100 && NR<=200{sub("PATTREN","NEWSTRING")} 1' file.txt > tmp && mv tmp file.txt</nowiki>
