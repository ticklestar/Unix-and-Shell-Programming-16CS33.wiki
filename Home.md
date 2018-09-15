Welcome to the Unix-and-Shell-Programming-16CS33 wiki!


NAME
**bzexe** - compress executable files in place  
SYNOPSIS
bzexe [ name ... ]  
DESCRIPTION
This tool will help you to compress the executable files in place and have them automatically uncompress and execute, when you run it. It is useful, when you want to move the executable files into system with small storage space. It may some amount of time before execution for the uncompressing operation.
The bzexe utility allows you to compress executables in place and have them automatically uncompress and execute when you run them (at a penalty in performance). For example if you execute ``bzexe /bin/cat'' it will create the following two files:


    -r-xr-xr-x  1 root  bin   9644 Feb 11 11:16 /bin/cat
    -r-xr-xr-x  1 bin   bin  24576 Nov 23 13:21 /bin/cat~
/bin/cat~ is the original file and /bin/cat is the self-uncompressing executable file. You can remove /bin/cat~ once you are sure that /bin/cat works properly.
This utility is most useful on systems with very small disks.  
OPTIONS
It has also got an option -d which decompresses the executables instead of compressing.



NAME
       **bzgrep** - helps to search for a particular string in files

SYNOPSIS
       bzgrep [ grep_options ] [ -e ] pattern filename...
       bzegrep [ egrep_options ] [ -e ] pattern filename...
       bzfgrep [ fgrep_options ] [ -e ] pattern filename...

DESCRIPTION
      grep command  is a powerful tool that searches for matching a regular expression against text in a file, multiple files or a stream of input. It searches for the pattern of text that you specify on the command line and prints output for you.
       Bzgrep is used to invoke the grep on bzip2-compressed files. All options specified are passed directly to grep. If no file is specified, then the standard input is decompressed if necessary and fed to grep. Otherwise the given files are uncompressed if necessary and fed to grep.
If bzgrep is invoked as bzegrep or bzfgrep then egrep or fgrep is used instead of grep. If the GREP environment variable is set, bzgrep uses it as the grep program to be invoked. 

