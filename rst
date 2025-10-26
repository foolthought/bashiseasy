#!/bin/bash
if [ -z $1 ]; then echo "Missing argument"
  echo -n "Filename? : ";	read file
else
  file=$1
fi
ls |grep $file"-bkt"> /dev/null
if [ ! "$?" == "0" ] ; then
  echo "Not found any backed up files"; exit
fi
PS3="Type the index of file to restore : "
select rsfile in $(ls |grep $file"-bkt") "Quit"
do
  if [ $rsfile == Quit ]; then echo "No restore"; exit; fi
  if [ -z $rsfile ]; then
    echo "Wrong select"; continue
  fi
  if [ -e $file ]; then
    echo -n "File $file is existing, Overwrite [y/n] ? "
    read answer
    if [[ "$answer" == "n" ]]; then echo "No restore"; break; fi
  fi
  echo "Restoring file : $rsfile to $file"
#  cp -p $rsfile $file
  tar -xzf $rsfile $file
  echo "Restored file : $rsfile to $file"
  break
done
