The Command Line
----------------

The **command-line interface** is a traditional way of interacting with
a computer, using only a keyboard; pointing devices such as a mouse are
not utilized. When using the terminal, all input must be typed, and the
characters appear at the bottom of the screen. To start a program, you
type the program's name and options and press the Enter key; usually
some output text will be displayed on the screen. This is in contrast to
a **graphical interface**, where a pointing device is used to interact
with the program's window.

A **command-line argument** is an item of information provided to a
program when it is started. A program can have many command-line
arguments that identify sources or destinations of information.

In this course we will print commands in a grey box, like below:

```
cd /nics/d/home/username
```

In this command example, the command is `cd` and the command line
argument is `/nics/d/home/username` (where `username` is your personal username).

A **command-line option** (also known as a flag or switch) modifies the
operation of a command; the effect is determined by the program. Types
of options include but are not limited to:

-   Short options are single letters preceded by a single hyphen.
    Mode-flag options that do not take following arguments can be ganged
    together; thus, if -a and -b are mode options, -ab or -ba is also
    correct and enables both. The argument to an option, if any, follows
    it (optionally separated by whitespace).

```
ls -lh
```

-   Long option keywords (rather than keyword letters) are preceded by
    two hyphens. They cannot be ganged together without separating
    whitespace. An option argument (if any) can be separated by either
    whitespace or a single “=” (equal sign) character.

```
ls --help
```

In many programs you can print the usage explanation by typing the name
of the command followed by “--help” (for some programs “-h” also works).

File System Navigation
----------------------


In linux, all files are gathered into directories. The first or top
directory is called **root** and is specified by the “/” symbol. All
other “/” indicate a relationship between a parent directory and a child
directory or file. There are two path types for specifying the location
of a file or directory:

-   With the **absolute path** you can refer to any file or directory in
    linux by starting with the “/” symbol (root) and then listing
    children directories separated by “/” until you reach your file or
    directory. Note that only an “/” at the beginning of a path
    specifies the root.
-   With a **relative path** you may reference any other file or
    directory relative to your **working directory** (the directory you
    are currently “in”). When using a relative path, you will not start
    your reference with the “/” symbol but with either the parent
    directory of your working directory (“..”) or a file/directory in
    your working directory.

![File Hierarchy](http://160.36.205.61:8095/sites/default/files/files_chart.jpg)

In the above diagram, the user is located in the `/nics` directory.  The tree in the middle shows organization of two sets of folders, one starting with `nics` and the other with `lusture`.  The lefthand column shows the relative and absolute path to each folder in the `nics` directory; the righthand column is the same for folders in the `lusture` directory.  Note that folders can have the same name (`NetID` at the bottom) if they have unique paths.


### pwd - Print Working Directory

When you first log into Newton, you will be dropped into your home
directory. To view your location in the directory structure type the
following command:

```
pwd
```

This stands for **P**rint **W**orking **D**irectory. Your directory will
look like the following:


```
/nics/d/home/username
```


### ls - List Directory

This stands for **L**i**S**t directory contents. To view what is in your
working directory type the following command:

```
ls
```

When you first log in into newton, the command should return nothing.
After you completed the homework, you should see the files you
generated.

### cd - Change Directory

File system navigation is achieved using the command ```cd```. This stands
for **C**hange **D**irectory. The command “cd” followed by “..” tells cd
to enter the parent directory.

```
cd ..
```

When “cd ..” is used in the user directory, we will leave the user
directory and enter the home directory:
**from** ```/nics/d/home/username``` **to** ```/nics/d/home```. If we use the ```ls```
command in the home directory we should see the user directories of all
other users who have an account on Beacon. To go back to our home
directory type:

```
cd username
```

As long as you know the file path, you can access any directory with `cd`.
Using relative paths, you can also navigate to a parent directory and
enter another of its child directories; for example ```cd ../username```. If
you know the absolute path to the directory, you can type it directly;
for example ```cd /nics```. A shortcut to return to your home directory is
to type ```cd``` without any arguments.

### Tab Complete

On the command line, type ```cd /ni``` and then hit tab. This will “tab
complete” the word “nics”. You can try with the rest of folders in the
command:

```
cd /nics/d/home/username
```

Tab complete will save time when navigating and searching for files.

File Manipulation
-----------------

### mkdir - Make Directory

In your home directory, use the following commands to create a directory
and enter it:

```
mkdir linux_tutorial
cd linux_tutorial
```

This will create a child directory in your current directory. For
instance if you were in ```/nics/d/home/username``` you will have created the
directory:

```
/nics/d/home/username/linux_tutorial
```


Note that you can also create a directory using an absolute path. For
instance you could have created the same directory with the following
command from any directory:

```
mkdir /nics/d/home/username/linux_tutorial
```

### cp - Copy

We will use ```cp``` to copy files from the rnaseq folder to the directory
we just created. The command usage is ```cp [OPTION] SOURCE DEST```, where `SOURCE` is the file to be copied and `DEST` is where it will go. First,
view the files in the linux_tutorial directory of the rnaseq folder
using its *absolute path*.

```
ls /lustre/projects/rnaseq_ws/linux_tutorial
```

To **copy a single file** from one directory to the one we're in, using
```.``` as the `DEST` tells cp to use the working directory as destination.

```
cp /lustre/projects/rnaseq_ws/linux_tutorial/file.txt .
```

To make a copy of a file in the **same directory**, type:

```
cp file.txt file_copy.txt
```

To **copy a directory**, the command requires the recursive option ```-r```.  The recursive option tells the program to include all subdirectories.

```
cp -r /lustre/projects/rnaseq_ws/linux_tutorial/rhymes/ . 
```

To copy all the contents from the source directory at once, the
[wildcard](https://github.com/statonlab/rnaseq_workshop/wiki/Linux-Review-Part---2#searching-and-wildcards "wikilink") character ```*``` selects all files in the specified directory, and, with the `-r` option, all files within subdirectories as well. 

```
cp -r /lustre/projects/rnaseq_ws/linux_tutorial/* .
```

### mv - Move

There may be times where instead of copying the file in the current
directory, you would like to move it to another directory. In these situations, you can
use the command:

```
mv textfile.txt directory/
```

The ```mv``` command may also be used to **rename** a file. For example and
using the *relative path*:

```
mv directory/textfile.txt directory/textfile_new_name.txt
```

When moving a **directory**, use ```mv -r```.

### rm - Remove

To permanently **delete a file** use the following command.

```
rm delete_dir/delete_file.txt
```

To **delete a directory** you must add the recursive (-r) option.

```
rm -r delete_dir
```

Create and View Files
---------------------

### cat - Concatenate

This command will output all the contents of a file to the screen. It is
most useful when you would like to combine files to one another.

```
cat file.txt
```

If you accidentally run `cat` without giving it a command line argument
you will notice that the cursor moves to the next line and then nothing
happens. Because we didn't specify a file, cat instead reads from
something called STDIN ([Piping and
redirection](https://github.com/statonlab/rnaseq_workshop/wiki/Linux-Review-Part---2#piping-and-redirection "wikilink")) which defaults to the
keyboard. If you type something then hit <enter> you will see `cat` mirror
your input to the screen. To get out of here you may press *Ctrl + c*
which is the universal signal for Cancel in Linux.

### nano - Simple text editing

Using ```nano FILE``` will either open a text file for editing or create it
if it didn't exist. Some things to consider about `nano` are:

-   The version installed on Newton does not have undo/redo
    capabilities.
-   The `\^` character in nano stands for the **“Ctrl”** key.
-   Nano has a keyboard shortcut to cut **(\^K)** and paste **(\^U)**
    lines. After you cut a line and move it onto the clipboard (buffer),
    you can paste it multiple times. You can also use the copy/paste
    functionalities of your terminal, copying the selected fragment and
    pasting it under the cursor.
-   To use the cursor in nano type **```nano -m FILE```**.
    -   When you run nano with the `-m` option you can make a selection
        of text by double clicking on a letter and then single clicking
        on another letter. You may then cut/paste the text. To end
        selection mode, double click on a different letter.
-   The keyboard shortcut **(\^W)** allows you to search for words in
    your file. To find the next word use **Alt+W**.
-   WriteOut **(\^O)** means save. When you WriteOut you will prompted
    for a filename.
-   When you exit **(\^X)** without first saving you will be prompted to
    save or discard changes.

### head

This command will print the first 10 lines of a file to stdout and then
return the prompt. This is useful when you would like to view the header
of a file.

```
head rhymes/mary.pt1
```

You can modify the number of printed lines with the `-n` option.

```
head -2 rhymes/mary.pt2
```

### tail

This command is similar to head but instead of the first 10 lines of a
file, it will print the last 10 lines of the file to stdout. This is
especially useful for viewing the most recent entries in a log or error
file.

```
tail rhymes/mary.pt3
```