# Table of Contents:

1. [The Command Line](#the-command-line)
2. [File System Navigation](#file-system-navigation)
3. [File Manipulation](#file-manipulation)
4. [Create and View Files](#create-and-view-files)
5. [Searching and Wildcards](#searching-and-wildcards)
6. [Piping and Redirection](#piping-and-redirection)
7. [Transferring Files](#transferring-files)
8. [Further Learning](#further-learning)


# The Command Line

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


# File System Navigation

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


### pwd - Print Working Directory

When you first log into Beacon, you will be dropped into your home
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

This directory only has a storage capacity of 2Gb. We'll actually want to use a different directory to complete the course work. We'll learn to switch directories in a little while.

### ls - List Directory

This stands for **L**i**S**t directory contents. To view what is in your
working directory type the following command:

```
ls
```

When you first log in into beacon, the command should return nothing. You haven't created any files yet.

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

As long as you know the file path, you can access any directory with cd.
Using relative paths, you can also navigate to a parent directory and
enter another of its child directories; for example ```cd ../username```. If
you know the absolute path to the directory, you can type it directly;
for example ```cd /nics```. A shortcut to return to your home directory is
to type ```cd``` without any arguments.

Beacon home directories are limited to 2Gb in size. For this course we are instead
going to use the medusa directory, where there is a lot more room for files (although 
beware when doing real research, none of this storage has back ups!).

```
cd /lustre/medusa/username
```

### Tab Complete

On the command line, type ```cd /lu``` and then hit tab. This will “tab
complete” the word “lustre”. You can try with the rest of folders in the
command:

```
cd /lustre/medusa/username
```

Tab complete will save time when navigating and searching for files.

# File Manipulation

### mkdir - Make Directory

In your home directory, use the following commands to create a directory
and enter it:

```
mkdir linux_tutorial
```
You can make sure the directory now exists by listing the contents:
```
ls
```
Now you can actually move into the directory using cd:
```
cd linux_tutorial
```

This will create a child directory in your current directory. For
instance if you were in ```/lustre/medusa/username``` you will have created the
directory ```/lustre/medusa/username/linux_tutorial```.


Note that you can also create a directory using an absolute path. For
instance you could have created the same directory with the following
command from any directory:

```
mkdir /lustre/medusa/username/linux_tutorial
```

### cp - Copy
We have created a folder on the Beacon system that holds our class materials. Lets practice copying files from this location into your own space. We will use ```cp``` command to copy files from the course folder to the directory
we just created. The command usage is ```cp [OPTION] SOURCE DEST```. First,
view the files in the linux_tutorial directory of the course folder
using its *absolute path*.

```
ls /lustre/medusa/proj/UT-TNEDU0031
```

To **copy a single file** from one directory to the one we're in, using
```.``` tells cp to use the working directory as destination.

```
cp /lustre/medusa/proj/UT-TNEDU0031/linux_tutorial/gene_counts.txt .
```

To make a copy of a file in the **same directory**, type:

```
cp gene_counts.txt gene_counts_copy.txt
```

To **copy a directory**, the command requires the recursive option ```-r```.

```
cp -r /lustre/medusa/proj/UT-TNEDU0031/linux_tutorial/samples/ .
```

To copy all the contents from the source directory at once, the
[wildcard](https://github.com/statonlab/rnaseq_workshop/wiki/Linux-Review-Part---2#searching-and-wildcards "wikilink") character ```*``` selects all files and child directories in it.

```
cp /lustre/medusa/proj/UT-TNEDU0031/linux_tutorial/samples/* .
```

### mv - Move

There may be time where instead of copying the file in the current
directory, you would like to move it to another directory. Then, you can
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

# Create and View Files

### cat - Concatenate

This command will output all the contents of a file to the screen. It is
most useful when you would like to combine files to one another.

```
cat file.txt
```

If you accidentally run cat without giving it a command line argument
you will notice that the cursor moves to the next line and then nothing
happens. Because we didn't specify a file, cat instead reads from
something called STDIN ([Piping and
redirection](https://github.com/statonlab/rnaseq_workshop/wiki/Linux-Review-Part---2#piping-and-redirection "wikilink")) which defaults to the
keyboard. If you type something then hit <enter> you will see cat mirror
your input to the screen. To get out of here you may press <Ctrl> + c
which is the universal signal for Cancel in Linux.

### nano - Simple text editing

Using ```nano FILE``` will either open a text file for editing or create it
if it didn't exist. Some things to consider about nano are:

-   The version installed on Newton does not have undo/redo
    capabilities.
-   The **“\^”** character in nano stands for the **“Ctrl”** key.
-   Nano has a keyboard shortcut to cut **(\^K)** and paste **(\^U)**
    lines. After you cut a line and move it onto the clipboard (buffer),
    you can paste it multiple times. You can also use the copy/paste
    functionalities of your terminal, copying the selected fragment and
    pasting it under the cursor.
-   To use the cursor in nano type **```nano -m FILE```**.
    -   When you run nano with the -m command you can make a selection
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

You can modify the number of printed lines with the -n argument.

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

# Searching and Wildcards

### Finding a file

To find files in a directory, you can use ```find [PATH] -name PATTERN```.
By default PATH is your current directory. The find command will begin
looking in the starting directory you specify (PATH) and proceed to
search through all accessible subdirectories.

If you know the exact name of the file you would like to locate, you can
use the following code:

```
find /nics/d/home/username -name findme.txt
```

Here, you indicate “find” to search for the file named “findme.txt”
(argument for the command option -name) in the PATH /data/home/NetID and
any child directories. To indicate the directory you are currently in,
you can use either a ```.``` or nothing as PATH.

### Wildcards


The star wildcard character ```*``` can be used to represent zero
characters, all single characters or any string when you don't know what
the real character is or you don't want to type the entire name. The
question mark ```?``` is used as a wildcard character in shell commands to
represent exactly one character.

For example, if you are looking for a text file with the extension
“.txt”, the following command will return all text files in the current
and all children directories:

```
find . -name '*.txt'
```

Wildcards can also be used when you know only part of a file name. To
search for a file with the word “find” in the file name, use the
following command:

```
find . -name '*filename*'
```

Note that this is **case sensitive**. searching for “filename” will not
return results with “fileNAME”, “FILENAME”, “fIlEnAmE”, etc.

### grep

Grep is a command for searching text data-sets for lines matching a
string pattern such as ```grep [OPTION] PATTERN [FILE]```. This will return
all lines in the file that have at least one occurrence of the word
specified in PATTERN.

To search for text in a **single file** use the following syntax:

```
grep text file.txt
```

Grep can also be used in **multiple files**. To search for a **phrase**
add quotation marks around the phrase:

```
grep 'the lamb' rhymes/mary.pt*
```

To print every line which does **not match** the pattern use “-v”:

```
grep -v Mary rhymes/mary.pt1
```

To search for a word or phrase in all files in the current **directory**
and all children directories use the following:

```
grep -r 'Waldo' search_dir 
```

Grep can also be used to search for text in a file stream (see [Piping](https://github.com/statonlab/rnaseq_workshop/wiki/Linux-Review-Part---2#piping-and-redirection)).

```
ls | grep file
```

# Piping and Redirection

Stdin, stdout, and stderr are I/O streams. I/O stands for input/output.
This is how you communicate with a program and how programs communicate
with each other. When a program prompts you for information, it prints
to stdout. When you respond to the prompt you are entering information
into stdin. When a program or command prints results out to the
terminal, it prints to stdout. Stderr is a special type of stream that
will also be printed out to the terminal.

### Capturing Streams (I/O Redirection)

Certain programs will print their output to stdout. We can **capture**
stdout of that program and pass it to a text file.

```
cat file.txt > captured_stdout.txt
```

To take full advantage of ```cat``` we can feed it multiple files and output
their content to stdout. Enter the rhymes directory. This directory
contains 4 text files that each have a verse of a rhyme. We can use cat
to print out multiple verses to stdout:

```
cat mary.pt1 mary.pt2
```

Or, instead of typing the name of each file, we could use a wildcard and
then use the ```>```&gt;</code> operator, you will overwrite whatever is
contained in the destination file.

```
cat mary.pt* > mary_rhyme.txt
```

If you would like to **append** the first verse to the end of the rhyme
use the ```>>``` operator.

```
cat mary.pt1 >> mary_rhyme.txt
```

### Redirecting from a File

If we use the ```<``` operator then we can send data the other way. We will
read data from the file and feed it into the program via it's stdin
stream.

```
cat < mary_rhyme.txt
```

### Piping

Many times it is useful to pass stdout to the stdin of another program;
it is accomplished with pipes. The program upper.py is a Python program
that waits for a stream from stdin, converts it into an uppercase string
and passes it to stdout. It will loop forever, so press <ctrl>+c to end
the program.

```
python upper.py
```

Instead of manually entering values into stdin on the command line, we
can use ```cat``` to print the contents of a file to stdout followed by the
**pipe** operator ```|``` to feed the contents of stdout as input for
upper.py. The uppercase line will be printed to stdout.

```
cat file.txt | python upper.py
```

If we like, we can **capture** the output of this command in another
file.

```
cat file.txt | python upper.py > file_upper.txt
```

We can then view file_upper.txt to **confirm** that its contents are
uppercase.

```
cat file_upper.txt
```

# Transferring files

### Graphical Tools

In order to transfer your files from Newton to your local machine (or
vice versa), you can use **FileZilla**. Linux and OSX users also have
the option of using a command. FileZilla is cross-platform - available
for Windows, Linux, and OSX. FileZilla may be downloaded from this
[link](https://filezilla-project.org/download.php?type=client).

[Other Graphical Methods for Transferring Files](http://rnaseq.agbioinfo.utk.edu/index.php/Other_Graphical_Methods_for_transferring_files)

### Command Line (Linux/OSX)

An alternative to the graphical file browsers for Linux and OSX are the
following commands, scp, sftp, ftp, ftps. We will look at scp.

#### scp - Secure Copy

This command is used much like the copy command, but instead of copying
a file from one location on your computer to another location on your
computer you will copy to and from Newton. To copy a file from your
computer to Newton (while logged out) use the following syntax.

```
scp filename.tar.gz username@beacon.nics.utk.edu:/nics/d/home/username/linux_tutorial
```

To copy a file from Newton to your computer, use the following syntax.

```
scp username@beacon.nics.utk.edu:/nics/d/home/username/linux_tutorial .
```

The above command copies std.py to your current local directory “.”.

# Further Learning

### wc - Word Count

wc stands for word count and it does just that (as well as characters
and lines. By default it will give a count of all 3 but using command
line options we may limit it to just what we are after. -l gives lines
only, -w gives words and -m gives characters.

```
wc -l rhymes/mary_rhyme.txt
```

It is useful, for example, to count the number of gene entries in a
fasta file.

```
grep '>' file.fasta | wc -l
```

### sort

Sort will sort it's input. By default it will sort alphabetically but
there are many options available to modify the sorting mechanism.

```
sort rhymes/mary.pt1
```

### ln - Symbolic Links

Symbolic links or symlinks are files that act as pointers to other
files, called the “target”. You can then use the symlink the same way
you'd use the original file. i.e., modifications to files named by a
symbolic link will be reflected on the target file. This special file
avoids copying a file multiple times.

```
ln -s search_dir/dir1/file1.txt file1.txt
```

### stdout vs stderr

Program output will typically be sent to stdout. Errors will typically
be sent to stderr. This way program output can be captured with I/O
redirection without also capturing errors. By default stderr will be
printed to the terminal but it can also be captured like stdout. The
Python program std.py prints two statements. One statement is printed to
stdout and the other statement is printed to stderr. Running the script
without I/O redirection we see that both statements are printed to the
terminal. To run std.py call python followed by std.py.

```
python std.py
```

If we capture the output of the file using a redirect we find that, the
stderr is still output to the terminal

```
python std.py > stdout.txt
```

To capture both the stdout and the stderr statements to the same file,
we add the following paramter to the command.

```
python std.py > stdall.txt 2>&1
```

Many times it will be useful to capture stdout in one file and stderr in
another file. We use the following parameters to accomplish this.

```
python std.py > stdout.txt 2>stderr.log
```

Stdout will be captured in stdout.txt and stderr will be captured in
stderr.log.

### Compressing/Uncompressing files

When downloading files from the web you will often see the “.tar.gz”
file tag.

#### tar

The tar command creates an uncompressed archive of files. Tar is derived
from “tape archive”. To tar a group of files or a directory type the
following command.

```
tar -cvf tarball.tar mary.pt1 mary.pt2
```

The above command will create a tar file using “mary.pt1” and
“mary.pt2”. The above command uses the following parameters:

-   **c** - create a new archive
-   **v** - verbosely list files being archived
-   **f** - use archive file

To “untar” the file we use the following command.

```
tar -xvf tarball.tar
```

Instead of a create parameter, this command has the following parameter:

-   **x** - extract files from archive

Most of the time you will also want to compress your archive. To
compress your archive add the following parameter:

-   **z** - use gzip to compress/uncompress files

```
tar -zcvf tarball.tar.gz mary.pt1 mary.pt2
```

And to uncompress files.

```
tar -zxvf tarball.tar.gz
```

#### gzip

You may also come across files that have a “.gz” file tag but not the
“.tar” extension. This type of file can be created and opened with gzip.
To create a .gz file with gzip type the following command:

```
gzip mary_rhyme.txt
```

This will replace mary\_rhyme.txt with mary\_rhyme.txt.gz. If you would
like to keep the original file, use the following syntax:

```
gzip -c mary_rhyme.txt > mary_rhyme.txt.gz
```

The “c” parameter writes the zipped file to stdout. To unzip a file use
the following command

```
gzip -d mary_rhyme.txt.gz
```

THe “d” parameter stands for decompress. You may also use the command
g**un**zip.

```
gunzip mary_rhyme.txt.gz
```

Both of the above commands will not keep .gz files. If you would like to
unzip the files as well as keep the .gz files, use the following syntax.

```
gzip -dc mary_rhyme.txt.gz > mary_rhyme.txt
```

or

```
gunzip -c mary_rhyme.txt.gz > mary_rhyme.txt
```

You may zip a directory if you use the recursive parameter (-r).

```
gzip -r directory
```

### wget - Downloading from the web

To download a file you must have the url of the file. To obtain a file
url, you may right click on a link location and click “Copy Link
Location”.

![wget](http://160.36.205.61:8095/sites/default/files/wget.jpg)

```wget ```[```http://www.hardwoodgenomics.org/sites/default/files/gSSRs/white_ash_gssrs_v4.xlsx```](http://www.hardwoodgenomics.org/sites/default/files/gSSRs/white_ash_gssrs_v4.xlsx)

### The .bashrc file

The .bashrc contains custom variables, functions, and aliases. The
.bashrc file is located in the home directory of every user. You can
reach your home directory by typing the command.

```
cd
```

Any file that begins with a “.” is a "hidden file. To view hidden files,
use the all parameter “-a” with ls.

```
ls -la 
```

A hidden file can be opened like any other file.

```
nano .bashrc
```

#### The Alias

The alias allows you to customize a command. The following aliases
overwrite the default commands for rm, cp, and mv. The aliases add the
interactive parameter “-i”. The interactive parameter requires you to
confirm whenever you overwrite or delete a file.

```
alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'
```

The command alias is used followed by the alias name. The actual command
that is to be implemented by the alias name must be written in
quotations. You can also specify variables in the .bashrc.

```
export variable='This is a variable'
```

To call a variable, put a “\$” in front of the variable name. To view a
variable you can use the “echo” command.

```
echo $variable
```

After you have edited the .bashrc file you must “source” the file so
that the terminal will start using the settings contained in the .bashrc
file.

```
source .bashrc
```

You will have to source the .bashrc file for any terminals that were
open when you edited the .bashrc file. Any new terminals that are opened
after the file has been sourced will have the changes.

### chmod - Change Mode (permissions)

File permissions control who has access to a file. You can view file
permissions using the “ls” command and the “-l” command line argument
(long listing format).

```
ls -l
```

The first character will either be a “d” if the file is a directory or a “-” if it
is a not a directory. The rest of the file permissions are defined with
the following characters:

-   **r** - **r**ead: the ability to open a file and view it's contents
-   **w** - **w**rite: the ability to open and edit a file
-   **x** - e**x**ecute: the ability to execute an executable file

The permission column defines permissions for 3 types of user:.

-   The 2nd to 4th characters in the column define permissions for the
    user (owner of the file). The owner of a file can be found by
    viewing the third column in the results from the “ls -l” command. In
    the example, the file owner is “mmilans”.
-   The 5th to 7th characters define group permissions. The group to
    which a file belongs is specified in the 4th column of the results
    of “ls -l”. In the example, members of group “staton” have read
    and/or execute permissions.
-   The final three characters define permissions for all other users.
    This includes everyone else on Newton.

The following permissions are the default permissions when a file is
created on Newton. The file owner has read/write permissions on the file
and everyone else (including the group) has read permission on the file.

```
-rw-r--r-- 1 mmilans staton   53 May  1 14:03 file.txt
```

There are several ways to use chmod. However you must be the owner of
the file/directory or be root before you can do any of these things. One
is the **octal mode**, which uses the eight numbers from the table below
(taken from [wikipedia](http://en.wikipedia.org/wiki/Chmod#Octal_modes))
to specify permissions for each class.

  | #  | Permission               | rwx  |
  |----| -------------------------| ---- |
  |7   | read, write and execute  | 111  |
  |6   | read and write           | 110  |
  |5   | read and execute         | 101  |
  |4   | read only                | 100  |
  |3   | write and execute        | 011  |
  |2   | write only               | 010  |
  |1   | execute only             | 001  |
  |0   | none                     | 000  |

If you would like to give read/write permissions on a file to yourself
and your group (and no one else) you could use the following command.

```
chmod 660 file.txt
```

The first number “6” gives read and write permissions to you. The second
“6” gives read and write permissions to your group. The last number,
“0”, gives no permissions to all others. If you would like to give the
ability to read and execute a program to everyone you could use the
following command.

```
chmod 555 upper.py
```

Each class - user, group, and other - is assigned read and execute
permissions with the number “5”. In documentation, you may see a
functionally equivalent octal chmod command given with four digits, such
as the following command.

```
chmod 0555 upper.py
```

You may ignore the extra “0” at the beginning of the class permissions.

chmod also has a **symbolic mode**. Commands are constructed from
options from the following three tables (also taken from
[wikipedia](http://en.wikipedia.org/wiki/Chmod#Symbolic_modes)).

|Reference  | Class     | Description
|-----------| --------  |-----------------------------------------------------------------------------
|```u```    |     user  | the owner of the file
|```g```    |     group | users who are members of the file's group
|```o```    |     others| users who are neither the owner of the file nor members of the file's group
|```a```    |     all   | all three of the above, same as ```ugo```

|Operator   |Description
|---------- |------------------------------------------------------------------------------
| ```+```   |     adds the specified modes to the specified classes
|  ```-```  |      removes the specified modes from the specified classes
|  ```=```  |      the modes specified are to be made the exact modes for the specified classes

|Mode   | Name       | Description
|------ | ---------  |--------------------------------------------------|
|```r```|    read    |    **r**ead a file or list a directory's contents|
|```w```|    write   |    **w**rite to a file or directory              |
|```x```|    execute |   e**x**ecute a file or recurse a directory tree |

The symbolic chmod command option is built with three components, the
reference to the class, the operator, and the mode. If you would like to
give the same permissions given above to a file (read and write to you
and your group), you could use the following command.

```
chmod ug=rw file.txt
```

If you would like to give read and execute permissions to everyone for
your script you could use the following command. Note that the instead
of using “ugo”, you are able to use “a” (all).

```
chmod a=rx upper.py
```

If at some point you would like to remove execute permissions from
everyone and only allow yourself to execute a script, you can use the
following command to remove permissions.

```
chmod go-rx upper.py
```

If you would like to give permissions back to your group but not to
everyone else you could use:

```
chmod g+rx upper.py
```

### Additional resources

This review only scratches the surface of what you can do with linux.
There are numerous books, tutorials, websties, and other resources for
further learning on your own.

#### Man - Manual page

Man is short for manual. For a quick explanation of how a command works
type the man followed by the command name.

```
man ls
```

The man page will provide syntax and an explanation of command line
arguments. You may navigate up and down the man page with the arrow
keys. To exit the man page type **q**.

#### Google Fu

Whenever you run into a problem, there is a good chance that someone
else has already experienced the problem and solved it. Google is an
excellent first step in solving linux problems.