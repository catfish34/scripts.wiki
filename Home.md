#!/bin/bash
number_of_backups="$(ls -la /home/pureftp/b-admin/1C/backups/ |grep -c 5368709120)"
if [ "$number_of_backups" -gt 3 ]
then
/usr/bin/find /home/pureftp/b-admin/1C/backups/ -type f  -mmin +7200 -print0 | xargs -0 rm -f
fi
