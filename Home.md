![.png](https://github.com/manasinaik/manasi/blob/master/Ubuntu%2064-bit-2018-09-19-14-44-09.png)![.png](https://github.com/manasinaik/manasi/blob/master/Ubuntu%2064-bit-2018-09-19-14-40-48.png)Welcome to the manasi wiki!
Welcome to the unix wiki!

command name: gzip

gzip is a file format and a software application used for file compression and decompression. The program was created by Jean-loup Gailly and Mark Adler as a free software replacement for the compress program used in early Unix systems, and intended for use by GNU (the "g" is from "GNU"). Version 0.1 was first publicly released on 31 October 1992, and version 1.0 followed in February 1993. 
gzip command compresses files. Each single file is compressed into a single file. The compressed file consists of a GNU zip header and deflated data.
If given a file as an argument, gzip compresses the file, adds a “.gz” suffix, and deletes the original file. With no arguments, gzip compresses the standard input and writes the compressed file to standard output.

gzip option:

-a   --ascii
          Ascii text mode:convert end-of-lines using local conventions.
          This option is supported only on some non-Unix systems.For
          MSDOS ,CR LF is converted to LF when compressing,and LF is converted
          to CR LF when decompressing. 


-c   --stdout--to-stdout
     Write output on standard output; keep original files unchanged. 
     If there are several input files, the output consists of a
     sequence of independently compressed members. To obtain better
     compression, concatenate all input files before compressing them.


