# How To Find Out My Linux Distribution Name and Version
cat /proc/version
# check free space 
du ./* | sort -nr | cut -f2- | xargs du -hs | more
ls -S -l | more
du -sh <DIRECTORY>     <---- only size of the directory with subdirectories
# something to delete (eg. all trace files older than 5 days)
find ./ -type f -name '*.trc' -mtime +5 -exec rm -f {} \;