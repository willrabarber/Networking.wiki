30 6 * * 7 find '/folder/folder/folder/' ! -iname '*XXX*' -mtime +31 -exec rm -f {} \; 

Find files over 31 days old and delete them.