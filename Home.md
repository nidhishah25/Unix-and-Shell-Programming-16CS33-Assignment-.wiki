LESSKEY(1)                 General Commands Manual                LESSKEY(1)


NAME         top
       
      lesskey - specify key bindings for less


SYNOPSIS         top
       lesskey [-o output] [--] [input]
       lesskey [--output=output] [--] [input]
       lesskey -V
       lesskey --version


DESCRIPTION         top
       Lesskey is used to specify a set of key bindings to be used by less.
       The input file is a text file which describes the key bindings.  If
       the input file is "-", standard input is read.  If no input file is
       specified, a standard filename is used as the name of the input file,
       which depends on the system being used: On Unix systems,
       $HOME/.lesskey is used; on MS-DOS systems, $HOME/_lesskey is used;
       and on OS/2 systems $HOME/lesskey.ini is used, or $INIT/lesskey.ini
       if $HOME is undefined.  The output file is a binary file which is
       used by less.  If no output file is specified, and the environment
       variable LESSKEY is set, the value of LESSKEY is used as the name of
       the output file.  Otherwise, a standard filename is used as the name
       of the output file, which depends on the system being used: On Unix
       and OS-9 systems, $HOME/.less is used; on MS-DOS systems, $HOME/_less
       is used; and on OS/2 systems, $HOME/less.ini is used, or
       $INIT/less.ini if $HOME is undefined.  If the output file already
       exists, lesskey will overwrite it.

       The -V or --version option causes lesskey to print its version number
       and immediately exit.  If -V or --version is present, other options
       and arguments are ignored.

       The input file consists of one or more sections.  Each section starts
       with a line that identifies the type of section.  Possible sections
       are:

       #command
              Defines new command keys.

       #line-edit
              Defines new line-editing keys.

       #env   Defines environment variables.

       Blank lines and lines which start with a pound sign (#) are ignored,
       except for the special section header lines.
COMMAND SECTION         top
       The command section begins with the line

       #command

       If the command section is the first section in the file, this line
       may be omitted.  The command section consists of lines of the form:

            string <whitespace> action [extra-string] <newline>

       Whitespace is any sequence of one or more spaces and/or tabs.  The
       string is the command key(s) which invoke the action.  The string may
       be a single command key, or a sequence of up to 15 keys.  The action
       is the name of the less action, from the list below.  The characters
       in the string may appear literally, or be prefixed by a caret to
       indicate a control key.  A backslash followed by one to three octal
       digits may be used to specify a character by its octal value.  A
       backslash followed by certain characters specifies input characters

![lesskey1](https://github.com/nidhishah25/Unix-and-Shell-Programming-16CS33-Assignment-/blob/master/lesskey1.PNG)


![lesskey2](https://github.com/nidhishah25/Unix-and-Shell-Programming-16CS33-Assignment-/blob/master/lesskey2.PNG)