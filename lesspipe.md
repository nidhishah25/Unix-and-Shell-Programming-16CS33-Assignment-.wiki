NAME
    lessfile, lesspipe - "input preprocessor" for less.  



SYNOPSIS
     lessfile, lesspipe  



DESCRIPTION
  
  This manual page documents briefly the lessfile, and lesspipe commands. This manual page was written for the Debian GNU/Linux distribution because the input preprocessor scripts are provided by Debian GNU/Linux and are not part of the original program.
lessfile and lesspipe are programs that can be used to modify the way the contents of a file are displayed in less. What this means is that less can automatically open up tar files, uncompress gzipped files, and even display something reasonable for graphics files.

lesspipe will toss the contents/info on STDOUT and less will read them as they come across. This means that you do not have to wait for the decoding to finish before less shows you the file. This also means that you will get a 'byte N' instead of an N% as your file position. You can seek to the end and back to get the N% but that means you have to wait for the pipe to finish.

lessfile will toss the contents/info on a file which less will then read. After you are done, lessfile will then delete the file. This means that the process has to finish before you see it, but you get nice percentages (N%) up front.  

USAGE
   
    Just put one of the following two commands in your login script (e.g. ~/.bash_profile):

  eval "$(lessfile)"

or


  eval "$(lesspipe)"  


![less](![lesspipe](https://github.com/nidhishah25/Unix-and-Shell-Programming-16CS33-Assignment-/blob/master/less.PNG))
