# Intro to bash for bioinformatics - becoming efficient on the command line  
by Else Mikkelsen, Bioinformatics postdoc at the Biodiversity Research Centre, University of British Columbia  
Last updated: December 2026  

Welcome! This workshop is designed to provide an entry into using the command line and building pipelines in bash. It is designed to start from the beginning and require no prior experience on the command line, while  providing enough tips and tricks to remain useful to users with an intermediate level of experience. It focuses on practical skills with no computer science background expected. It focuses on command line skills that can be applied to any area of bioinformatics (or beyond).  

If you already have some experience working on the command line, you may wish to skip over the first few sections.

This workshop is designed to be delivered as an in-person series, but if you have found this content outside of that context, welcome and I hope you find it useful!  

# **This workshop is currently a work-in-progress**  

### Contents:  
[Anatomy of the Command Line](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#anatomy-of-the-command-line)  
[Directories and paths](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#directories-and-paths)  
[Running commands - basic navigation commands](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#running-commands---basic-navigation-commands)  
[Flags](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#flags)  
[Looking at files](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#looking-at-files)  
[Piping and building pipelines](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#piping-and-building-pipelines)  
[Making a file from scratch](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#making-a-file-from-scratch)  
[grep, regex, and globbing](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#grep-and-regex-and-globbing)  
[sed](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#sed)  
[bash variables](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#bash-variables)  
[PATH](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#path-variable)  
[for loops, while loops, and if statements](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#for-loops-while-loops-if-statements)  
[gnu parallel](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#gnu-parallel)  
[time](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#time)  
[htop](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#htop)  
[awk](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#awk)  
[file permissions](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#file-permissions)  
[Aliases](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#aliases)  
[installing programs](https://github.com/elsemikk/Intro_to_command_line/blob/main/Intro_to_command_line.md#installing-programs)  

# Part 1: Navigating the command line  

## Anatomy of the Command Line  

### Broad overview and terms  
Most of the time when using computers, we are using a **graphical user interface** (GUI), something that lets us point our mouse and click on buttons or browse through menus. Chances are you are reading this on a graphical user interface right now. A more direct way of communicating with the computer is through the **command line**, where you type lines of text containing commands for the computer. To use the command line, you need a program called a **shell** to interpret your commands, and the most popular shell used in bioinformatics (and more widely) is **bash**. Bash is used with Linux and UNIX operating systems, and also comes installed on macs. To use the shell, you need an application referred to as a **terminal**. The terminal is the application you open and interact with, the command line is where you type your commands, and the shell (bash) is the program that interprets your commands and tells your computer what to do.  

Here, we will go over the basics of working on the command line and writing simple bash code. This requires you to have access to a terminal program with bash. Accessing that varies depending on your operating system. In practice, most bioinformatics work is done on a server accessed remotely, rather than done locally on a laptop. In this workshop, we will be working on a Linux server - the instructions will have been emailed to you ahead of time, and we will spend the first few minutes making sure you are logged in.   

Here are general instructions for getting into a terminal:  
*Linux* if you are on Linux, you should already have an application called Terminal, which can be opened from your applications, or with `ctrl + alt + t`.  
*Mac* if you are on Mac, you should have an application called Terminal. It is often located in your `Applications/Utilities` subfolder; [this page](https://support.apple.com/en-ca/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/mac) from Apple explains more about how to open it on different MacOs versions if you are having trouble locating it. Note that the default shell that comes with newer macs is not bash, it is zsh - it is extremely similar, so almost all of the code in this tutorial will work the same, but if you do more complicated things you may notice a difference.  
*Windows* Windows doesn't come with bash, so you will need to install it yourself. One popular option is [git bash](https://gitforwindows.org/). Alternatively, you can just `ssh` into a server if you have access to one. If working on a Windows machine, there are a few things to keep in mind: 
* Bash uses forward slashes (`/`) rather than back slashes (`\`) in computer paths. If you copy-paste a path from your filesystem, you will have to change the back slashes to forward slashes.  
* If using WSL, pasting may be different. If you are having difficulty, try ctrl+shift+insert.  

Once you have your Terminal open, you will see a screen with some text on it that should look something like this:  

<img width="1019" height="644" alt="image" src="https://github.com/user-attachments/assets/80226990-1bd3-4b14-b8f4-39223d0228c5" />

The colours may be different - those can be customized - but it should look similar. On the bottom line, it will show your username, then an "@" symbol, then the IP address or server name of your computer, then a ":" symbol, then the directory you are in (usually a "~" symbol when you first start up - explained below), and finally a "$" symbol. Next to the `$` is the command prompt where you type/paste commands.  

# Directories and paths  

Before we get started, lets go over a couple more pieces of computer jargon - **directories** and **paths**. A directory is more-or-less the more technical term for a folder. All files on a computer are located within a directory, and directories are organized in a nested hierarchy. The top-most level of the nested hierarchy is called the **root** (eg, `C:\` on Windows or `/` on Linux), and other directories branch off from the root. The list of nested directories from the root to a given file is called the file's **path**. For example, the path to the Downloads directory on my laptop is `/Users/else/Downloads` (`Downloads` is nested within my `else` directory, which is nested within my `Users` directory, which is nested within my root directory (`/`).  

One special path is your home directory. This can be represented with the shortcut `~` (the "tilde"), and is usually the directory that you start out in when opening a new terminal. For example, on my laptop, my `~` directory is `/Users/elsemikkelsen`.  

# Running commands - basic navigation commands  

To run a command, type or paste the command into the command line, and then hit enter.  

Here we will go over some of the most commonly used commands: commands for getting around on the command line.  
* `pwd` - print current working directory  
* `ls` - lists the contents of your current working directory  
* `mkdir name_of_directory` - makes a new directory  
* `cd name_of_directory` - change to a new working directory  
* `rmdir name_of_directory` - remove (delete) an empty directory 
* `man name_of_command` - open the manual for a command (then press "q" to quit the manual)

First, find out where you are in your computer's filesystem using the `pwd` command ("print working directory"). This will print text as output in the next line of your terminal. This printed output text is called "standard output". The standard output of `pwd` will be the full path from the root of your computer's filesystem to your current working directory. When you run commands, your working directory is the default place where your computer will look for input files, and is the default place where output files appear, so it is important to always know where you are (what your current working directory is).  

To find out what is in your working directory, type `ls` into your command prompt, then hit "enter". The text that pops up in your terminal (the "standard output" of `ls`) is a list of all the files in your current working directory.  

Next, let's move around the filesystem. We can do this using the `cd` ("change directory") command. To use it, type `cd` followed by a space, then the name/path of the directory you want to move to. If the directory you want to move to is in your current working directory, you can just give the name of the directory. If it is somewhere else, you will have to specify the path to that directory. Let's move into the directory for this tutorial. If you downloaded the tutorial folder manually, you will need to know where on your computer it ended up.  

Assuming the tutorial folder is in your current working directory, you enter it like this:
```bash
cd Intro_to_command_line
```  

Now that we are in the tutorial directory, let's start by making a new directory. We can make a directory using the `mkdir` command: just type `mkdir` followed by a space, then the name of the new directory. For example, run:  
```bash
mkdir test
```  
If you now run `ls`, you will see a new directory named `test`. Let's enter this directory:  
```bash
cd test
```  
If you run `ls`, you should see nothing - we are just in an empty directory that we just created. Let's go back up. There are a few ways we can do this. We could specify the whole path to the folder above us (starting from the root `/`). Alternatively, we could use a handy shorthand. In bash, a single dot `.` stands for your current working directory. If you run `cd .` nothing will happen - you will change directories to the directory you are already in. Two dots `..` stands for the directory just above your working directory. Run:  
```bash
cd ..
```  
That should bring you back up to the directory we were just in. You can stack these together, for example `cd ../../..` to go up three levels. You can also use them to navigate to other folders relative to your working directory. For example `cd ../raw_data` to go up one level and then down into a directory called `raw_data`.  
One last `cd` trick: You can use `cd -` as shorthand to go back to your previous working directory, a handy shortcut if you find yourself constantly needing to move back and forth between two directories.  

At this point, make sure you are back in the main tutorial directory. Let's delete that test folder we just made. You can delete directories using the `rmdir` command. Run it like this:  
```bash
rmdir test
```  
If you run `ls`, you should now see that the test directory is gone. Careful! There is no "undo" on the command line. Luckily, `rmdir` will refuse to delete a directory that is not empty.  

Now let's move on to some slightly more complex commands. Before we do, here are some important general tips for running commands on the command line:  
* Commands are very sensitive to the presence of spaces. If you have a space in the name of a file/directory, it can cause huge headaches as bash will see the space-separated chunks as separate things, not parts of the same name. If you must deal with files/directories with spaces in the name, enclose the name in quotes (eg "Name of file") so that bash understands that the space-separated words are pieces of the same name. As best practice though, don't include spaces in the name of any file or directory - instead_you_can_experiment_with_underscores, OrYouCanTryWritingInCamelCase.  
* Different types of quotes are interpreted differently. Single and double quotes mean different things, and critically, curly quotes will cause errors. Spot the difference: `" vs ' vs “ vs ‘`. When you are writing code, make sure you are using a *plain text editor* or code editor to use straight quotes instead of a *rich text editor* that may make your quotes curly. Plain text editors include [Visual Studio Code](https://code.visualstudio.com/) and [Sublime Text](https://www.sublimetext.com/). Examples of rich text editors (avoid!) include Microsoft Word and Google Docs.  
* Many text editors will also add invisible characters called "carriage returns". You will not be able to see these in your document, but the command line sure can! These invisible characters break code and cause major headaches; using a plain text editor meant for code that is set to not add carriage returns will avoid that problem.  
* Unlike an interactive text editor, you can't use your mouse to click to move the text cursor. If you made a typo and need to go back, you have to use your arrow keys to move the cursor backwards. (Exception: Macs often let you point-and-click to move your cursor - just hold down the `option` key when you click).  
* Time saver: in many systems, you can press ctrl+a to jump your cursor to the start of the line, and then ctrl+e to jump back to the end of the line. Saves some time if you made a typo way at the beginning of the line!  
* to get help with a command or remind yourself of its flags, you can use the `man` command to open the command's manual page. For example, to open the manual for `mkdir`, do `man mkdir`. To exit the manual and return to the command line, type `q` to quit. (Note, `man` is not included in Git bash).
* when typing on the command line, most setups will allow you to do "tab completion": when you are halfway through typing something, you can press "tab" and it will try to fill in the rest of the word with names of files in your working directory or commands that bash knows about, etc. This can help to avoid typos. It will only auto-complete if there is only one possible way to finish the word - if there are multiple choices that bash can see, pressing tab twice will give you a list of possibilities. 

## Flags  
An important aspect of running commands on the command line is setting flags. These are settings that can alter the behaviour of the command you are running. They are usually single letters or short words, that are placed after a command (separated by a space), like this: `command -a -b -c --flag_d`. That command has four flags: `-a`, `-b`, `-c`, and `--flag_d`. Flags are attached to dashes - generally a single dash for single-letter flags or two dashes for flags that are words. If a flag is a word, it cannot have a space in it (instead, underscores `_` can be used). Often, there will be two synonymous flags you can choose between that do the same thing, a single-letter option for brevity, or a short-word option you can use to make it easier to remember what it does when you go back and read your code in the future.  

The other thing we have given some commands is/are argument(s). These are also settings that alter the action of the command you are running or the flag you set - they are often the name of input files or output files, or parameters that you need to change/specify for the program you are running. These are distinguished from flags because they are not preceded by dashes. Sometimes arguments are required (eg, `mkdir` would not have anything to do if you didn't tell it the name of the directory it should make), and sometimes they are not required (eg, `ls` defaults to listing your current working directory if you don't give it any arguments).  

Let's add some flags to `ls`. If we just run `ls`, it will tell us the contents of our current working directory. If we add  the flag `-l` and run `ls -l`, it will now give us a more lengthy summary of our files, including handy information like the size of our files, which user owns them, and date/time when they were last modified. Let's now add another flag, `-h`: `ls -l -h` or `ls -lh` (for single-letter flags, you can either give each flag their own dash, or smoosh them together behind the same dash, whatever style looks best to you). `-h` stands for "human-readable", and will convert the file sizes from number of bytes to abbreviations (K for Kilobyte, M for Megabyte, etc).   

Now let's add a flag to `mkdir`. `mkdir` has a couple default behaviours that can be annoying: it won't make multiple levels of nested directories at the same time, and it gives us an error message if we try to make a directory that already exists. If we add the `-p` flag, it will change those behaviours: it will make nested ("parent") directories as needed, and won't give us a message if we try to make a directory that already exists.  Try it:  
```bash
mkdir test_directory/test_subdirectory #won't work if test_directory doesn't exist
ls
mkdir -p test_directory/test_subdirectory #makes test_directory and test_subdirectory at the same time
ls
mkdir test_directory/test_subdirectory #gives a message warning us that it already exists
ls
mkdir -p test_directory/test_subdirectory #doesn't give any message, just does nothing
ls

#clean up our tests
rmdir test_directory/test_subdirectory
rmdir test_directory
```  
(Turning off `mkdir`'s warning messages may seem pointless at first, but saves us from getting endless messages spat out at us if we have to re-run pipelines that involve huge numbers of `mkdir` commands)  

# Looking at files

Now we will look at some important commands for reading and manipulating files:  
* `cat` - read a file (or text input on the command line) and print the contents
* `cp` - copy a file  
* `mv` - move (and possibly rename) a file  
* `rm` - remove (permanently delete) a file  
* `less` - look at a file on the command line (without printing anything). Press `q` when done looking. 
* `head` - print only the first lines of a file  
* `tail` - print only the last lines of a file  
* `wc` - count the number of lines/words/characters  
* `cut` - print only specific column(s) from a file  
* `sort` - sort input  
* `uniq` - remove repeated lines (if they are adjacent)  
* `paste` - merge files horizontally (paste columns together line-by-line)  

The first command we will look at is `cat`, which stands for "concatenate". This is a handy and frequently-used command that reads contents of a file and prints them out. The most simple way to run it is `cat Name_of_file`. Let's try it by looking at a file stored in the `input_data` directory of this tutorial:  
```bash
cat input_data/ABBABABA1.txt
```  
That will print the contents of the file `ABBABABA1.txt`.  
`cat` can also take multiple files as input and concatenate them together in the order they are listed. For example:  
```bash
cat input_data/ABBABABA1.txt input_data/ABBABABA2.txt
```  
That will print the contents of `ABBABABA1.txt` and then the contents of `ABBABABA2.txt`.  
Often, we need to save this output, rather than just printing it to the command line. We can redirect it to a file using the `>` symbol to point to a file where the output should be printed. This could be just the file name (in which case it will appear in your current working directory), or it could also include a path to save it in a different directory. Warning! Redirecting output using `>` will overwrite the contents of the file if it already exists, without any warnings. There are many sad stories of people losing their work by accidentally overwriting files using `>`. When a file is overwritten in that way, it is called "clobbering".  
Let's use `cat` to combine two files together and save the results.  
```bash
#make a new folder to hold the results
mkdir -p processed_data

#combine the two files and save the results in our new folder
cat input_data/ABBABABA1.txt input_data/ABBABABA2.txt > processed_data/ABBABABA_concatenated.txt
#note we saved it to a subdirectory of our current working directory, processed_data 
```  
Oops! It turns out there is a third file we forgot about, `ABBABABA3.txt`. We could add it by running `cat input_data/ABBABABA1.txt input_data/ABBABABA2.txt input_data/ABBABABA3.txt > processed_data/ABBABABA_concatenated.txt`, which would erase and remake `processed_data/ABBABABA_concatenated.txt`, but that's an annoying solution since we are undoing work we just did. Instead, we can concatenate `ABBABABA3.txt` to the end of `processed_data/ABBABABA_concatenated.txt` without overwriting it, by using `>>` instead of `>`, like this:  
```bash
cat input_data/ABBABABA3.txt >> processed_data/ABBABABA_concatenated.txt
#make sure you only run that once! If you run it again, it will concatenate another copy of ABBABABA3.txt to the end of the file
```   
`>` and `>>` are special components of bash code. Both are used to redirect output to a file, but `>` starts the file fresh while `>>` appends things to a file without modifying/overwriting any content that may already be there.  

A few more basic actions we often need to do are to copy, move, or delete files. Copying a file is done with `cp`, which makes a duplicate of the file. This duplicate can be in the same or different directory. If it is in the same directory as the original, it needs to have a new name (you can't have two files with the same name in the same directory), but if it is in a different directory it can have the same name as the original.  
Let's make a backup of our new `processed_data/ABBABABA_concatenated.txt` file before doing anything else:  
```
#make a new directory to store backups
mkdir -p backups

#copy our file into the backup folder
cp processed_data/ABBABABA_concatenated.txt backups/ABBABABA_concatenated_backup.txt
```
When running `cp`, we have to provide two arguments: first give the name/path of the original file we want to copy, and then give the name/path of the duplicate we want to create.  
Let's backup `ABBABABA1.txt` too: 
```bash
cp input_data/ABBABABA1.txt backups/ABBABABA2.txt
```  
Oops! Did you see that typo? We accidentally named our ABBABABA**1** backup ABBABABA**2**! Let's rename it before we confuse our future selves. We can rename files using the `mv` command. `mv` moves a file from one place to another, without leaving a copy of the original behind (unlike `cp`). We can move files from one directory to another, or we can "move" files within the same directory. When we move files, we can keep their name or change their name. That means that we can edit the name of a file by "moving" it within the same directory to a different name, like this:  
```bash
mv backups/ABBABABA2.txt backups/ABBABABA1.txt
```  
Similar to `cp`, to use `mv`, provide the name/path of the file you want to move, followed by the name/path that you want to move it to. Note that there are a couple shortcuts: if you want to move it to a new directory without changing the name, you can just give the name of the directory to move it to without further specifying a name for the file, and `mv` will just keep the file's name unchanged. (Careful! Make sure that directory exists, otherwise you will rename your file to the name of the non-existent directory you intended it to move to).  
Let's try some more:  
```bash
#copy a file to a new folder without specifying a new name for the file
cp input_data/ABBABABA1.txt backups

#rename a file without moving it to a new directory
mv backups/ABBABABA1.txt backups/blueberry

#copy another file and specify a new name for the file
cp input_data/ABBABABA2.txt backups/blueberry
```
Whoops! Look what just happened. We copied a file to a place where there was already a file with that name (`backups/blueberry`). `cp` overwrote that file without any warning. This is another type of file "clobbering" to watch out for, which both `cp` and `mv` can do. If our old version of `backups/blueberry` was an important file, it would be gone - better hope we had a backup!  

Next, we can delete files using `rm`. `rm` removes (permanently deletes) files that we list. For example, we can delete `backups/blueberry` like this: `rm backups/blueberry`. Careful! Here again there is no "undo". By default, bash will not ask whether you are sure, it will go ahead an execute the command, and the file will be gone (this behaviour can be altered using bash aliases explained later). Be very careful when executing `rm` commands - there are some joke or malicious "advice"/memes out there that try to trick new coders into erasing their whole filesystem using `rm`! Directories can be deleted recursively (including all their contents and subdirectories) using `rm -r` - a powerful tool that can be very useful when you need to delete whole directories with thousands of files, but a command that can be catastrophic when used by mistake! Don't experiment with that one until you are very confident about its usage.   

Now let's take a look at `processed_data/ABBABABA_concatenated.txt` which we made previously. However, this is a big file, it would not be convenient to run `cat processed_data/ABBABABA_concatenated.txt` and have all that text print to our command line - over 1000 lines. Instead, let's use another handy command: `less`, which lets us scroll through files without printing the whole thing to our terminal.   

Let's try it: 
```bash
less processed_data/ABBABABA_concatenated.txt
```  

Your screen will now show the contents of `processed_data/ABBABABA_concatenated.txt`. From here, you can scroll up and down to look through the file. There are a series of keyboard shortcuts to help navigating when using `less`, for example:  
* press `spacebar` to jump to the next "page"  
* type `G` (uppercase) to go to the end of the file  
* type `g` to go to the start of the file  
* type `/` to search the contents of the file: first type `/`, then what you want to search for, then `enter`. For example, try typing `/Trinidad` and hitting "enter".  

If you get stuck while typing something, press `ctrl + c` to cancel what you just typed.  
To exit `less` and go back to the command line, type `q` for "quit".  

Another nice way to preview files is using `head` and `tail`. `head` prints only lines from the beginning of a file, while `tail` prints only lines at the end of the file. Try it out:  
```bash
head processed_data/ABBABABA_concatenated.txt  
tail processed_data/ABBABABA_concatenated.txt
```  
By default, they print 10 lines. We can change this using the `-n` (AKA `--lines`) flag. For example `head -n 5 processed_data/ABBABABA_concatenated.txt` prints only the first 5 lines while `tail -n 5 processed_data/ABBABABA_concatenated.txt` prints only the last 5 lines. You can also use `-` or `+` symbols to remove only the first/last n lines without knowing exact what line number they are. Try comparing the results of these:    
* `head -n 2` AKA `head -n +2`: print the first two lines (start at the beginning and then stop at line 2).  
* `head -n -2`: remove the last 2 lines (start at the beginning and then stop at line -2, ie, 2 lines before the end). Not all versions support using negative line numbers with `head`, in which case you get the error message `head: illegal line count`.  
* `tail -n 2` AKA `tail -n -2`: print the last two lines (start 2 lines before the end and print until the end of the file)  
* `tail -n +2`: remove the first line (start at line 2 and print until the end of the file).  

<img width="361" height="354" alt="image" src="https://github.com/user-attachments/assets/ca0fc1c7-bc67-4e09-a69c-411c89926f4d" />

Another useful piece of info to know about a file is how long it is. We can look at this using the `wc` (word count) command.  
Try running: 
```bash
wc processed_data/ABBABABA_concatenated.txt
```  
This will show you three pieces of info: the number of lines in the file, the number of words, and the number of bytes. Often all we want to know is the number of lines, which we can specify using the `-l` flag, like this: `wc -l processed_data/ABBABABA_concatenated.txt`. This syntax is useful for calculating the sizes of datasets we are working with, in cases where each line represents a data point.   

### Exercises  
1) Make a directory named `exercise_1`, and then make a  subdirectory named `exercise_1/exercise_1_subdirectory`. Change your working directory to enter `exercise_1/exercise_1_subdirectory`, and then make another directory in `exercise_1` named `exercise_1_subdirectory2` without changing your working directory again.
2) Make a copy of `processed_data/ABBABABA_concatenated.txt` and place it in `exercise_1/exercise_1_subdirectory`. Rename that file `exercise_1_testfile.txt`. Then, move it into `exercise_1/exercise_1_subdirectory2`.  
3) Look at the last 30 lines of `input_data/placeholder.txt`. Then in a separate command, determine the length of `input_data/placeholder.txt`  
4) Use your favourite rich text editor (MS Word, Google Docs, etc) to type the following command, then copy-paste it into the command line: `mkdir "test_directory_exercise1"`. use `ls` to look at the results. Now try typing mkdir `"test_directory_exercise1"` directly into the command line. Do you see any differences?

<details>
  <summary>Answers</summary>

1) Here is some example code:  
```bash
mkdir exercise_1
mkdir exercise_1/exercise_1_subdirectory
cd exercise_1/exercise_1_subdirectory
mkdir ../exercise_1_subdirectory2
```

2) Here is some example code:  
```bash
cp processed_data/ABBABABA_concatenated.txt exercise_1/exercise_1_subdirectory
mv exercise_1/exercise_1_subdirectory/ABBABABA_concatenated.txt exercise_1/exercise_1_subdirectory/exercise_1_testfile.txt
mv exercise_1/exercise_1_subdirectory/exercise_1_testfile.txt exercise_1/exercise_1_subdirectory2
```

3) Here is some example code:  
```bash
tail -n 30 input_data/placeholder.txt
wc -l input_data/placeholder.txt
```

4) The rich text editor likely turned the straight quotes `"` into curly quotes `“`. While straight quotes get interpreted by bash and ignored, curly quotes get taken literally, so the curly quotes would have been incorporated into the name of the folder while straight quotes were not. Did this happen with the rich text editor you used?  
</details>  


--- 

#### Break

---

# Part 2: Pipelines  


## Piping and building pipelines

Often, we want to do many different manipulations to data, and it is a waste of time and storage space to keep saving intermediate files for every single step. The way to avoid this is through pipelines - passing data directly from one command into the next, such that the output of one command is the input for the next. This is not only more convenient, it is often faster, because your computer doesn't have to waste precious milliseconds writing data to the disk and then reading it again, instead keeping the data in its memory when passing between commands. When you have multiple cores available (almost always the case), the computer can also work on both commands at the same time as it goes through the input - much faster when you are dealing with huge bioinformatics datasets.  

To build a pipeline, you use "pipe" symbols (`|`) to separate commands, for example like this: `command_one --settings input_file | command_two --settings | command_three --settings > output_file`. Data passes through the pipes between commands. You can string together as many commands as you would like as long as the commands are able to receive input from "standard input" (stdin) and send output through "standard output" (stdout).  
Let's take a moment to go through that jargon. There are three streams of data on the command line: `stdin`, `stdout`, and `stderr`:   
* `stdin`: "standard input" - a stream of input data that is either read from a file (using `<`), typed by the user on the keyboard, or passed to a command using a pipe `|`. Some commands accept `stdin` as input and will do something with that data, while others wouldn't know what to do with it. For example, `mkdir` does not do anything with stdin, since all it can do is make directories.  
* `stdout`: "standard output" - a stream of output data that is produced by a command. By default this is printed as text to the terminal, but it can also be redirected to be saved to a file (using `>` or `>>`) or piped to another command using `|`. Many commands produce `stdout`, but some do not - for example, `mkdir` does not produce any stdout (it makes a directory without printing anything). When `stdout` is sent into a pipe `|`, the pipe turns it into the `stdin` for the next command.   
* `stderr`: "standard error" - another stream of output that is produced by a command; usually error messages or other extra info that is not needed in the main output, for example status updates. By default it is printed to the command line, and will not be redirected with `|` or `>` or `>>` - that way warnings and status updates don't get mixed in with your data. If you want to save `stderr` text to a file, use `2>` or `2>>`. To make it go to the same place as standard output so it is mixed together with `stdin`, use `2>&1`. To make it not be printed at all, use `2>/dev/null` (those things are explained farther below).  
* Note that in a pipeline, the `stdout` output of one command becomes the `stdin` input for another command when passing through a pipe `|`.

<img width="1193" height="91" alt="Figure showing the anatomy of a pipeline, with 3 commands linked by pipe symbols. Standard output of each command passes to a pipe symbol and turns into standard input for the next command. In the last command, the standard output is sent to a redirect symbol, which sends the data to be printed to a file instead." src="https://github.com/user-attachments/assets/2b3df7ac-963a-4360-a191-6e9706ee7475" />

Figure. Anatomy of a pipeline. In this example pipeline, data flows through pipes from one command to the next, with the pipe symbol `|` turning standard output of one command into standard input for the next. In the last command, the output is instead sent to a redirect symbol `>` which sends the data to be printed to a file. (Note that there are many different variations for pipelines - especially in how the input is read, whether commands have flags and/or arguments, and what is done with the final output, but most follow the same general anatomy).  

Now let's build a pipeline to find out how many samples are in our dataset. Scroll back to look at the file `processed_data/ABBABABA_concatenated.txt`. This file contains sample names in column 2. These samples might be repeated multiple times. To find out how many samples we have, we should see how many unique sample IDs occur in column 2. We can do that using the `cut`, `sort`, `uniq`, and `wc` commands. (There are of course fancier ways we could code it in other languages, but let's build a pipeline with just bash basics).  

First, let's isolate column 2. `cut` grabs the columns that we specify, and we can use the `-f` flag to tell it which fields (column numbers) to select. By default, `cut` expects columns to be tab-delimited, otherwise we would need to tell it what delimits our columns using the `-d` flag.  
Let's check that it works! To avoid printing out the whole long file, let's just grab the first 5 lines with `head` and pass those to `cut` as a test. Try these:  
```bash
head processed_data/ABBABABA_concatenated.txt | cut -f 2
head processed_data/ABBABABA_concatenated.txt | cut -f 2-4 #we can ask for a range of columns
head processed_data/ABBABABA_concatenated.txt | cut -f 2-4,6 #we can also use commas to list columns
head processed_data/ABBABABA_concatenated.txt | cut -f 1 -d "3" #we can ask it to use anything we want as the column delimiter
```

So far, `cut -f 2` does what we want, selecting the column containing our sample names. Now, let's remove any duplicates. We can do this using the `uniq` command, which deduplicates any repeated lines to keep only one copy of each. However, `uniq` only compares adjacent lines, so repeated lines have to be right after to each other to be detected. We can ensure this will be the case by using the `sort` command to sort the lines. This will sort lines alphanumerically - if we wanted to, we could change that behaviour (for example `--ignore-case` to treat upper and lower case characters the same, `-n` AKA `--numeric-sort` to sort numerically, or `-r` AKA `--reverse` to reverse the sort). If we hadn't already isolated the column we wanted, we could also specify which field(s) to sort on by using `-k` AKA `--key` to specify the column numbers. By default, `sort` uses whitespace as a column delimiter, which we could change that using `-t`.    
Let's try some out:  
```bash
head processed_data/ABBABABA_concatenated.txt | cut -f 2 | sort  
head processed_data/ABBABABA_concatenated.txt | cut -f 2 | sort -r #reverse order  
head processed_data/ABBABABA_concatenated.txt | sort -k 2 #sort on column 2
``` 
Especially compare how it treats numbers with different settings:  
```bash
head processed_data/ABBABABA_concatenated.txt | cut -f 8 | sort #sort alphanumerically by default  
head processed_data/ABBABABA_concatenated.txt | cut -f 8 | sort -n #sort numerically  
```

Can you decipher what this is doing?  
```bash
head processed_data/ABBABABA_concatenated.txt | cut -f 8 | sort -t "." -k 2 -n
```
<details>
  <summary>Answer</summary>
 It is taking column 8 and then sorting it by the numbers after the decimals, numerically (It is using the "." as the column delimiter).  
</details>  

`head processed_data/ABBABABA_concatenated.txt | cut -f 2 | sort` is doing what we want. We can then send it to `uniq` to deduplicate the list. Another nice thing `uniq` can do is to count how many times each line was repeated using the `-c` flag (neat but not what we need right now).

```bash
head processed_data/ABBABABA_concatenated.txt | cut -f 2 | sort | uniq
head processed_data/ABBABABA_concatenated.txt | cut -f 2 | sort | uniq -c #counts the number of times each sample occured
```

`head processed_data/ABBABABA_concatenated.txt | cut -f 2 | sort | uniq` is doing what we want.  
Lastly, we just need to count how many samples are in this de-duplicated list. We can do that using `wc -l`. Let's commit this time and run it on the whole file, instead of running `head` first.  
```bash
cut -f 2 processed_data/ABBABABA_concatenated.txt | sort | uniq | wc -l
```  
There we have it, the number of samples in the file.  
Oh, but wait! You may have noticed earlier that one of the lines in the file was the header, not an actual sample! Our number is therefore one too high. We could just subtract this in our heads, but what if we forget about the header the next time we run this code? Let's get rid of it. There are two easy ways to do this - we could use `tail` to cut it off, or we could use pattern matching to exclude it. We have already learned about `tail`, so try building a pipeline incorporating `tail` to remove the header from our count.  
<details>
  <summary>Solution</summary>
    
Here are two possible answers:  
```bash
tail -n +2 processed_data/ABBABABA_concatenated.txt | cut -f 2 | sort | uniq | wc -l
```  
or  
```bash
cut -f 2 processed_data/ABBABABA_concatenated.txt | tail -n +2 | sort | uniq | wc -l
```  
(We can put tail before or after `cut`, but we can't put it after `sort`, since we don't necessarily know ahead of time where it will end up after sorting).  

</details>  

One last basic file editing piece for our toolkit is `paste`. The `paste` command can take multiple files/inputs and merge them horizontally as columns, separated by tabs (by default).  

Let's pretend that our SampleID data was in a different file than the rest of our data, and we need to put them together. If you are here early, try setting up this scenario yourself first using `cut`. Take all the sample names (column 2) out of `processed_data/ABBABABA_concatenated.txt` and save them to a new file named `processed_data/toy_SampleID`. Then, make another file named `processed_data/toy_OtherColumns` which has all the columns *except* the sample names.  

<details>
  <summary>Solution</summary>

We can set up this scenario like this:  
```bash
cut -f 2 processed_data/ABBABABA_concatenated.txt > processed_data/toy_SampleID  
cut -f 1,3- processed_data/ABBABABA_concatenated.txt > processed_data/toy_OtherColumns
```

</details>  

Now we have set up a scenario where we have our data split across two files with corresponding rows. Let's try putting those files back together. We can use `paste` to do that:  
```bash
paste processed_data/toy_SampleID processed_data/toy_OtherColumns > processed_data/toy_MergedColumns
```  
Check if it worked: `head processed_data/toy_MergedColumns`  
Note that `paste` will paste them together in the order you specify.  
When using `paste`, make sure you are very confident that all of your lines are in the same order! Paste will not warn you if your files are sorted differently or differ in length.  

### Side note: Redirecting standard error
Before we move on, let's talk about standard error (stderr) - this is often error messages, but it can also include useful status updates that we may want to save (programmers can make whatever they want get printed as `stderr`). Redirecting `stderr` is similar to redirecting `stdout`, but the code is slightly different so that you can redirect stderr and stdout to separate places as needed. By default, `stderr` gets printed to the command line, and if you redirect the `stdout`, `stderr` will continue to get printed to the command line. To redirect `stderr`, instead of using `>` or `>>`, use `2>` or `2>>`. (The inputs and outputs are assigned "file descriptors": "2" is stderr, while "1" is stdout and "0" is stdin). For example: `command --settings input_file > output.txt 2> errors.log` will send stdout and stderr to separate files. This is handy for saving error messages to a log so that you can refer to them later if needed.  
Try it out:  
```bash
mkdir test #will give you the warning "mkdir: test: File exists" if the directory "test" already exists. If you don't get the warning message, try running this command a second time.

#redirect stderr to a file
mkdir test 2>> error_messages.txt #if you already ran "mkdir test" previously, it will give an error message. However, you won't see it, as it has been printed to error_messages.txt

#read the error messages you saved:
cat error_messages.txt

#cleanup
rmdir test
```

If you want the `stderr` to instead be printed alongside `stdout` in the same file (with the lines interspersed as they are generated), you can use `2>&1` which means "send stderr to the same place as stdout". For example: `command --settings input_file > output.txt 2>&1` will send both `stderr` and `stdout` to the same place, `output.txt`. This can be handy when both `stdout` and `stderr` are log messages that you want to save to a single log file, or if you want to be able to send error messages through a pipe to be processed by the next command. Note order of operations matters! Bash will read the steps one-at-a-time. If you run `command --settings input_file 2>&1 > output.txt`, stderr will still be printed to the terminal instead of saved to `output.txt`, because at the time bash reads `2>&1`, it does not yet realize that stdout is going to get sent to `output.txt`. It interprets it one at a time like this: "oh, stderr is getting redirected to the same place as stdout, which right now is being printed to the command line, so that means I need to print stderr to the command line. Oh, stdout is getting redirected to a file, I will print stdout to that file", it doesn't make the leap in logic that stderr should therefore also be redirected to that file.   

We can also use another trick to make error messages go away entirely - we can redirect the standard error to a place called `/dev/null`. This is a special device which acts like a "black hole" in the computer. It is empty, and any data that gets sent to it is immediately discarded. Redirecting our error messages to `/dev/null` via `2>/dev/null` gets rid of them so they never get printed. This can be useful when you need to loop through 2000 files with commands that produce a lot of `stderr` messages and you just don't want all that text flying at you on the command line, and you don't want to save it anywhere.  

# Making a file from scratch
So far, we have looked at moving around and manipulating files. Now, let's make some files from scratch on the command line. This saves us from needing to switch into a graphical user interface text editor to make a text file (and sometimes you will be working on servers that have no access to graphical user interface text editors at all).  

Four tools useful for building up new text files from scratch include:  
* `cat` - read a file (or text input on the command line) and print the contents
* `echo` - print something 
* `printf` - print something
* `nano` - edit a text file

### cat
We have already used `cat` to print the contents of a file or concatenate files together. We can also use `cat` in a slightly different way - instead of making `cat` open a file to read the contents, we can give cat nothing, like this: 
```bash
cat
```  
`cat` will then wait infinitely for us to type input. Anything we type (`stdin`) it will print (to `stdout`).  
To end the session with `cat`, type `ctrl+d` for "done". Try typing whatever you want (and hitting enter) before ending the session with `cat`.  
That didn't really do anything, `cat` just repeated everything we typed back at us. To be more useful, we can redirect the `stdout` to a file, using `>` or `>>`.  
Try this out: 
```bash
#make a folder to hold the output so we stay organized
mkdir -p output_data

cat > output_data/testing_cat.txt
```  
Type anything you want, then press `ctrl+d` when you are done. Take a look at the file you made: `less output_data/testing_cat.txt` (press `q` to exit `less`).  
A few things of note:  
* use `>` when you want to overwrite any existing content that may exist, use `>>` when you want to append something to the end of a file without overwriting it.
* `cat` interprets your "enter" key as a linebreak (newline character). These are invisible to us but those characters are visible to bash. Make sure to remember a final linebreak on the last line of your file (press "enter" on your last line before exiting with "ctrl+d"), otherwise your last line will have no linebreak character, something that may cause problems if you use that file for anything in bash. (This is something we normally never really have to think about when writing with rich text editors like Microsoft Word).
* there is no backspace after you move to a new line. Once you hit enter and move to the next line, `cat` has already sent that previous line through `stdout` and it has been written to your file.
* if you exit `cat` with ctrl+c ("cancel") instead of ctrl+d ("done"), the line you are currently on will not be written.

One typical use-case for `cat` is creating very short text files that we need as input for other commands, and that are easy to copy-paste or type on the command line. For example, let's create a file listing some species names:  
```bash
#make a folder to hold our metadata so we stay organized
mkdir -p metadata

cat > metadata/Ceratopipra_species.txt
```
Copy-paste the contents below into the terminal, hit "enter" once to generate a linebreak if needed, then type ctrl+d to finish.
```
rubrocapilla
chloromeros
erythrocephala
mentalis
cornuta
```
Now check that the file looks ok: `cat metadata/Ceratopipra_species.txt` or `less metadata/Ceratopipra_species.txt` (press `q` to exit `less`). 

### echo
`echo` is an alternative way to print text to a file. It requires less interaction than `cat`, so is handy in pipelines where you don't want to worry about typos or where you need to make a lot of files. It has the disadvantage of needing to explicitly write out linebreaks, such that you can't just copy-paste multiple lines of text like we did above.  
Let's test it out:  
```
echo "this is a test"
echo test
echo do I need quotation marks
echo "column1 column2" | cut -f 2 -d " "
echo "how many characters are in this sentence" | wc -c
echo "column1\tcolumn2" #in some versions, \t will by default be interpreted as a tab, while in others it is not
echo "Here is a random number: $RANDOM" #we can include variables in echo - these are explained farther below
```
`echo` just repeats whatever we give it as an argument and passes it to `stdout`, whether that means printing to our terminal or passing the content through a pipe. We can use that to build text files.  
Let's use `echo` to make a phylogenetic tree file, something that many population genetics programs ask for as input:  
```bash
echo "(cornuta,(mentalis,(erythrocephala,(rubrocapilla,chloromeros))))" > metadata/Ceratopipra_phylogeny.nwk
```  
Now check that the file looks ok: `cat metadata/Ceratopipra_phylogeny.nwk` or `less metadata/Ceratopipra_phylogeny.nwk` (press `q` to exit `less`). 
Note that echo automatically adds a newline character to the end of whatever it prints.  

### printf
`printf` is a slightly more standardized way of printing that has more formatting options than `echo`. `echo`, while a very mainstream tool, has the problem of working slightly differently on different versions of bash, so you can't always be sure what its output will be if you are working with text that has any complications like backslash characters. `printf` deals with backslashes and formatting very consistently.  

Try these:  
```
printf "this is a test"
printf test
printf do I need quotation marks #this only prints the word "do" - you do need quotation marks when you have a space you want to print!
printf "column1 column2" | cut -f 2 -d " "
printf "how many characters are in this sentence" | wc -c #one fewer than echo - because echo added a newline character
printf "column1\tcolumn2" #the \t is interpreted as a tab
printf "Here is a random number: $RANDOM" 
```
Those probably look a little wonky - unlike `echo`, `printf` didn't add any newline characters to our output, because we didn't ask it to. Without an invisible newline character, our terminal didn't move to a new line. Newlines are represented by a "\n" (make sure to use a backslash `\` not a forward slash `/`), and we can add "\n" where we want linebreaks to be when using `printf`.  

Let's fix those up a bit by telling `printf` to include linebreaks at the end of our printing:  
```
printf "this is a test\n"
printf test\n #without quotes, the \n didn't get interpreted as a newline character
printf "test\n"
printf "column1 column2" | cut -f 2 -d " "
printf "how many characters are in this sentence" | wc -c #one fewer than echo - because echo added a newline character
printf "column1\tcolumn2\n" #the \t is interpreted as a tab
printf "Here is a random number: $RANDOM\n" 
```
We can use this when building files. For example, let's remake our `Ceratopipra_species.txt` using `printf` instead of `echo`:  
```bash
#make a folder to hold the metadata if it doesn't already exist
mkdir -p metadata

printf "rubrocapilla\nchloromeros\nerythrocephala\nmentalis\ncornuta\n" > metadata/Ceratopipra_species.txt
```  
Now check that the file looks ok: `cat metadata/Ceratopipra_species.txt` or `less metadata/Ceratopipra_species.txt` (press `q` to exit `less`).  

### nano

`nano` is a slightly more fancy command that allows the user to edit text files interactively in the terminal. Let's try it.
Run: 
```bash
#make a folder to hold the output, if the folder doesn't already exist
mkdir -p output_data

nano output_data/nano_test.txt
```
This will open the editor with a new blank file, where you can type anything you want, and navigate using the arrow keys (like the command prompt, you can't point-and-click in `nano`).  
To save your progress, type "ctrl+o" ("o" for "out"). It will ask you to confirm/modify the name of the file - press "enter" to confirm.  
To exit `nano`, type "ctrl+x". If you have unsaved changes, it will ask you whether you want to save - type "y" for yes (save) or "n" for no (discard changes).  

Let's try editing a configuration file - many bioinformatics programs use "config files" (or "param files") to set parameters when there are a large number of them, so that you don't need to have long commands with an unwieldy number of flags. Let's take a look at an example config file for the program STRUCTURE: `less input_files/STRUCTURE.params` (press "q" to exit).  
Now, let's imagine we need to make a version of this config file with a different value for the "burnin" (a parameter in that program) - we need to change the text `BURNIN  1000` to `BURNIN  5000`.  
First, make a copy of the file to edit:  
```bash
cp input_files/STRUCTURE.params input_files/STRUCTURE.burnin5000.params
```   
Now, edit the file: 
```bash
nano input_files/STRUCTURE.burnin5000.params
```  
Use the arrow keys to navigate to the second-last line, and modify it from `BURNIN  1000` to `BURNIN  5000`. When you are done, type "ctrl+o" to save (press enter to confirm), then ctrl+x to exit.

--- 

#### break

---

# Part 3

# grep and regex

A frequent task that we encounter is needing to filter files by grabbing or excluding particular lines. The tool to do this with is `grep`. `grep` takes a search pattern as an argument, and then goes through a file (or `stdin`) looking for lines that contain a match to that pattern. By default, the pattern can appear anywhere on the line, and `grep` will grab the whole line. Let's try it!

Let's go to our `processed_data/ABBABABA_concatenated.txt` file and grab all the lines that mention sample `S3`:  
```bash
grep "Ceratopipra_chloromeros_S3" processed_data/ABBABABA_concatenated.txt
```  
Let's pipe through two subsequent `grep` commands to grab all the lines that mention sample `S3` that also mention AtlanticForest:  
```bash
grep "Ceratopipra_chloromeros_S3" processed_data/ABBABABA_concatenated.txt | grep "AtlanticForest"
```  

We can also invert matches using the `-v` flag, which grabs all lines that *don't* match our pattern. This allows us to exclude lines.  
Let's pipe through two subsequent `grep` commands to grab all the lines that mention sample `S3`, and then *exclude* lines that involve AtlanticForest:  
```bash
grep "Ceratopipra_chloromeros_S3" processed_data/ABBABABA_concatenated.txt | grep -v "AtlanticForest"
```  

`grep` also includes a flag for counting: `-c`. `grep -c` returns the number of lines containing matches (essentially a shortcut alternative to passing the matching lines to `wc -l`.  
Let's count the number of lines involving `Ceratopipra_chloromeros_S3`: 
```bash
grep -c "Ceratopipra_chloromeros_S3" processed_data/ABBABABA_concatenated.txt

#alternative less efficient version:
grep "Ceratopipra_chloromeros_S3" processed_data/ABBABABA_concatenated.txt | wc -l
```

We can make our `grep` expressions more powerful using **regular expressions** ("regex"). Sometimes we may want to search for bits of text that are either more broad or more specific than just searching for a single plain string of text. Regular expressions are concise bits of code that communicate a particular text search pattern to the computer. For example, if you want to search for "the word blueberry, with either a capital B or lowercase b, but only if it occurs in the beginning of the line", you can communicate that to the computer concisely with the expression "^[bB]lueberry". Regex expressions are often difficult to interpret when reading them, as humans, and can become quite complex. Entire books have been written about writing regular expressions, but here we will focus on just a handful of tricks to get you going.  

Quick simple regex cheatsheet (we will go over these below)   
* [A-Za-z0-9] ranges  
* “^” start of line  
* “$” end of line  
* “.” wildcard  
* “*” repeats (including zero)  
* \t tab  
* \n newline (line break)  

Note that regular expressions are not unique to grep or to the command line - they are a general tool used in many programming languages and contexts. Working on the command line in bioinformatics, some of the most common contexts are: searching for lines using `grep`, conducting find-and-replace with `sed`, or doing more complex text manipulation with `awk`. What they have in common is that they are typically used to conduct matching - having the computer search through text to find matches to the regular expression.  

First, the basics: regex are composed of both plain characters that are taken at facevalue ("blueberry" means "blueberry"), and special characters that have a deeper meaning ("\t" means tab). The characters are case-sensitive, so searching for "blueberry" will not match "Blueberry".  
```bash
grep "S3" processed_data/ABBABABA_concatenated.txt #several matches
grep "s3" processed_data/ABBABABA_concatenated.txt #no matches
```
Letters and digits (`abc`, `ABC`, `012`, etc) are taken at face-value unless combined with special characters.  
We can build uncertainty into our regex using square brackets`[]`. Square brackets allow us to list multiple different characters/digits/etc that could occur in a match. For example, `"[ABC123]"` will match A, B, C, 1, 2, or 3. `"r[ua]n"` will match both "run" and "ran".  
```bash
grep "InambariE" processed_data/ABBABABA_concatenated.txt
grep "InambariW" processed_data/ABBABABA_concatenated.txt
grep "Inambari[WE]" processed_data/ABBABABA_concatenated.txt #matches both InambariW and InambariE
```

If we need to match a wide variety of digits/letters that are in sequence, we can simplify using ranges. For example, instead of typing `"[ABC]"` we can type `"[A-C]"`. The computer will understand ranges of letters (eg `"[A-Z]"`, `"[a-z]"` or numbers (eg `"[0-9]"`), just keep in mind that capital and lowercase letters are distinct, and the characters need to be in alphanumeric order.  

Some special characters are used as symbols to represent other aspects of matching. For example, the `$` character doesn't get interpreted as a dollar sign - instead, it means "end of the line". For instance, searching for "blueberry$" will match "blueberry" only if it occurs right at the end of a line. Conversely, `^` means "start of the line, so searching for "^blueberry" will match "blueberry" only if it occurs right at the start of a line. Combining those, searching for `"^blueberry$"` would match "blueberry" only when it is the only text in a line (ie, it stretches from the start to the end of its line).  

```bash
grep "chloromeros" processed_data/ABBABABA_concatenated.txt
grep "^chloromeros" processed_data/ABBABABA_concatenated.txt
```

The escape character, `\`, lets us change how a character is interpreted. It can give a plain character special meaning, or it can strip the special meaning off a special character. It acts on the character that immediately follows it:  
* `\n`: newline, matches a linebreak  
* `\t`: tab, matches a tab character  
* `\^`: escaped `^`, matches a literal `^` instead of the start of a line  
* `\$`: escaped `$`, matches a literal `$` instead of the end of a line  

If we want to match a literal backslash `\`, we can use an escape character `\` on a backslash `\`, to create the somewhat silly regex pattern of `\\`.  
Note: not all of this works with all versions of `grep`. On some versions of grep, to search `\t` as tab, you need the flag `grep -P`. Further, since `grep` searches line-by-line, it cannot search for `\n`, though that piece of regex is useful in other contexts.  

Two more frequently used special characters are `.` and `*`.  The `.` character is a wildcard - it matches anything. For example, `"A.."` matches any three characters starting with "A" - ABC, Art, Ant, Arm, A12, AAA, etc. The `*` character is the repeat character - it means that the thing right before it can be repeated any number of times, including zero. For example `"A*"` matches "AAAAAAAAAAAA" or "AA" or "A", etc... and it even matches "" (nothing). This is especially powerful to combine the two into `".*"`, which means "anything, any number of times (including zero). For example, `"A.*"` matches "Antbird", "Apple", "A123486 54321asdf ghjk", "A", etc.  
With those in hand (`.`, `*`, `^`, `$`, `\n`, `\t`), you can get quite a lot done. If you find yourself needing to accomplish more advanced text matching, there are quite a few more regex rules out there for more advanced pattern matching.  

Let's make some examples from a `.gff` file, which is a file used to store genome annotation data (the location of genomic features like genes or repetitive elements, etc).  
This GFF file is a small subset of genome annotation for the Willow Flycatcher. The original GFF file was 19 million lines in length (400,000 when trimmed down to the essentials), so the version in this repository is just a small piece of it to save space and computer power. It can take a long time to run commands on very large files, so it is often best to trial pipelines with small subsets like this.  

First, take a look at the file to see what you are working with.  
```bash
head input_data/Empidonax.gff
tail input_data/Empidonax.gff
wc -l input_data/Empidonax.gff
```
This is a tab-separated file with several columns describing the location of features in a genome assembly. Some relevant columns are: column 1 is genome assembly scaffold name, column 3 is feature type, columns 4 and 5 are start and end position, and column 9 is metadata about that feature.  

Let's go through some tasks with this file.

What proportion of entries in this file correspond to UTRs on chromosome 1?  
```bash
#how many entries are there?
#exclude the header, then count the lines. In a gff, the header starts with "##", so we can exclude lines that start with ## using regex with grep.
grep -v "^##" input_data/Empidonax.gff | wc -l

#how many entries are for chromosome 1? Chromosome name is given in at the start of the line in column 1 - how many lines start with "Chr1"?
grep -c "^Chr1_" input_data/Empidonax.gff

#how many of those are UTRs? Lines corresponding to 3' UTRs will be labelled with "three_prime_UTR"
grep "^Chr1_" input_data/Empidonax.gff | grep -c "three_prime_UTR"

#how many 3' UTR entries are there that are NOT for chromosome 1?
grep -v "^Chr1_" input_data/Empidonax.gff | grep -c "three_prime_UTR"

#pull out the entries for gene Empaln_JTW165311308 to see what it does
grep "Empaln_JTW165311308" input_data/Empidonax.gff
#hmm, looks like it's Threonylcarbamoyladenosine tRNA methylthiotransferase

#pull out just the entries for the exons of Threonylcarbamoyladenosine tRNA methylthiotransferase
grep "Empaln_JTW165311308" input_data/Empidonax.gff | grep "exon"

#pull out just the entry for the full gene of Threonylcarbamoyladenosine tRNA methylthiotransferase
grep "Empaln_JTW165311308" input_data/Empidonax.gff | grep "gene"

#the above did not work because the word "gene" is in the metadata for the mRNA entry as well, so that line got pulled out too. Use regex to specify you only want cases where the word "gene" is taking up a whole column (surrounded by tabs)
grep "Empaln_JTW165311308" input_data/Empidonax.gff | grep "\tgene\t"

#instead of piping between two grep commands, smoosh the above into one regex search pattern - look for lines containing the word "gene" surrounded by tabs, and then the word "Empaln_JTW165311308", allowing any text in between them
grep "\tgene\t.*Empaln_JTW165311308" input_data/Empidonax.gff 
```

# sed
`sed` is a powerful command line tool that can be used for a variety of tasks: here we will focus on using it to manipulate text through find-and-replace, one of its most common uses in bioinformatics. Technically, `sed` is a a complete programming language, but in practice it is primarily used for simple text editing tasks. `sed` is especially versatile when used with regular expressions (above). 

In bioinformatics, we are frequently faced with tasks that require us to delete text, add text, or find-and-replace text from text files. As long as we are able to precisely explain what we what to add/delete/replace, `sed` should be able to do it.  
The syntax of `sed`'s find-and-replace looks like this: `sed "s/text_to_find/text_to_replace_it_with/g" input.txt` or `cat input.txt | sed "s/text_to_find/text_to_replace_it_with/g"`.  
In that syntax, the `s` in `s/text_to_find/text_to_replace_it_with/g` stands for "substitute", and tells `sed` that this is a find-and-replace task. The `/` symbols are delimiting the text that we want to find and replace; we actually don't *need* to use `/` in particular, that is just a convention - we could use other symbols like `|` if we wanted to (`s|text_to_find|text_to_replace_it_with|g`) (which comes in handy when there are `/` in the text we want to find/replace). The `g` in  `s/text_to_find/text_to_replace_it_with/g` stands for "global" and tells `sed` to replace all possible instances of the text it finds - we will look at alternatives below.  

Let's start with some easy tasks. Imagine that there was just a taxonomic name change and a reviewer has asked that we update our files to reflect this change before publication. A taxon we are studying has had its name changed from *C. chloromeros* to *C. viridis*. Instead of going into our text files and changing the names by hand, we can ask `sed` to do it in a more robust and repeatable way. Let's start with the file `input_data/samples.txt`, which is a list of our sample names.  
```bash
sed "s/chloromeros/viridus/g" input_data/samples.txt > input_data/samples_renamed.txt
```
Check `samples_renamed.txt` to verify the change was made.  
Oops, our collaborator has requested that instead of changing the sample names to `viridis`, we change them to `chloromeros_viridis` so that it is easier for them to remember what each sample is. We could generate a third file, but we could also ask `sed` to edit the file in-place using the `-i` flag, like this:  
```bash
sed -i "s/viridus/chloromeros_viridus/g" samples_renamed.txt
```
That `sed -i` function to directly edit files is not available on all systems (for example, likely not if you are running bash on a mac). If you get an error message like "sed: 1: "samples_renamed.txt": unescaped newline inside substitute pattern", then you will have to produce an intermediate file instead, like this:
```bash
sed "s/viridus/chloromeros_viridus/g" samples_renamed.txt > temp
mv temp samples_renamed.txt
```

Check `samples_renamed.txt` to verify the change was made.  
Warning! `sed -i` directly edits a file in-place with no backup; changes are permanent and can't be undone if they don't go as expected.  

The range of things that `sed` can do becomes much broader when we combine it with regular expressions to more precisely or more broadly specify what text we want `sed` to find.
For example, let's imagine we want to change the headers of a DNA sequence file. These files are normally stored in `fasta` format, where headers always start with a ">" symbol. 
Let's imagine we want to add the sample name specifically to the start of a fasta header. We could do that like this:  
```bash
cat gene_fastas/sample1_ND2.fasta | sed "s/^>/>sample1 /g"
```  
That will have sed look for lines starting (`^`) with a ">" symbol, and replace the `>` with `>sample1 `. The rest of the original fasta header will still be there behind `>sample1 `... what if we want to have `sed` delete that pre-existing text, but don't know ahead of time what that text might be? We can use regular expressions to have `sed` grab the whole line starting with `>`, like this:  
```bash
cat gene_fastas/sample1_ND2.fasta | sed "s/^>.*$/>sample1/g"
```  
Here is where regex can start to look like a jumble that is hard to read without practice. `^>` is what we saw before - lines starting (`^`) with `>`. The `.*$` stands for "anything (`.`), repeated any number of times (`*`), until the end of the line (`$`). The `.*$` idiom comes in really hand when we want to grab everything up to the end of a line.  

Let's go back to a task we did manually before (with `nano`) - editing a STRUCTURE param file (`input_files/STRUCTURE.params`). Previously, we went in by hand to change the value of `BURNIN` from 1000 to 5000. Doing that by hand takes time and introduces opportunity for typos. Let's do that with `sed` instead.  
If we already know the current value of BURNIN, we could edit the file like this:  
```bash
sed "s/BURNIN  1000/BURNIN  5000/g"  input_files/STRUCTURE.params
```  
If we don't know the existing value of BURNIN in our file, we could edit it like this:  
```bash
sed "s/BURNIN.*$/BURNIN  5000/g"  input_files/STRUCTURE.params
```  
That will delete everything that originally came after `BURNIN` in our param file. That is fine for this case - the only other text in that line is usage notes. But what if we wanted to preserve those usage notes? Let's ask it to stop when it hits those usage notes, which in STRUCTURE param files start with `//`. Instead of grabbing everything to the end of the line (`BURNIN.*$`), let's only go until we encounter `//` (`BURNIN.*//`). We will also have to add `//` to our replacement text (`BURNIN  5000 //`) so that our output file still has those symbols delimiting the comments.  
```bash
sed "s/BURNIN.*///BURNIN  5000 ///g"  input_files/STRUCTURE.params
```  
Whoops! `sed` could not process that command. It is confusing the `/` symbols used as separators in its syntax with the '/' that is supposed to be part of our search pattern. No problem, we can just use something else as the separator in `sed`'s syntax, it is not picky. I like to use `|` in those cases:  
```bash
sed "s|BURNIN.*//|BURNIN  5000 //|g"  input_files/STRUCTURE.params
```  
You can use almost any character you want as sed's separator - whatever looks aesthetically nicest to you.  
```bash
sed "s~BURNIN.*//~BURNIN  5000 //~g"  input_files/STRUCTURE.params
```  

Now let's do some slightly more complicated edits with `sed`.  
Imagine that we are having a collaborator do the data visualization for our file `processed_data/ABBABABA_concatenated.txt`. Their code is very finicky, and they have sent us a list of edits that they want us to do on the file for their code to work:  
1) delete all underscores (_)
2) Edit all the population names in column 1 to start with the word "Population"
3) change the file from tab-delimited columns to space-delimited columns
4) make the numbers in the last column whole numbers by erasing the decimal places, don't worry about rounding up or down. (Hmm, seems like a questionable request, maybe we should have a conversation with our collaborator...)
5) add the following line of data: chloromeros Ceratopipra_chloromeros_EKM123 InambariW 0.00163709 0.0573107 0.912345 0.000563951 3821.99 250.512 249.310  

Try them out on your own first!  
Here are some solutions:  

<details>
  <summary>Solution</summary> 

We can test them out on a small subset of lines using `head`.  

1) To delete underscores, we can do find-and-replace, but instead of replacing underscores with something, we will replace them with nothing:  
```bash
head processed_data/ABBABABA_concatenated.txt | sed "s/_//g"
```  

2) To prepend text to column 1, we can take advantage that we are dealing with the start of the line, so we can sneak "Population" there by telling `sed` to put it at the start of the line:
```bash
head processed_data/ABBABABA_concatenated.txt | sed "s/^/Population/g"
```  

3) We can do a simple find-and-replace to turn all tabs into spaces. Tabs are designated by `\t`.  
```bash
head processed_data/ABBABABA_concatenated.txt | sed "s/\t/ /g"
```  

4) This one is trickier - we want to erase the decimal place and all the numbers that follow it, while affecting only the numbers in the last column without affecting the other columns. We can take advantage that the last column is right before the linebreak, which `sed` detects with the `$` sign. To build the regex, we need to "escape" the decimal signal so that sed interprets it as a literal `.` and not the special regex symbol for wildcard. We escape it like this: `\.`. The dot will then be followed by any number (`[0-9]`), with numbers repeated any number of times (`*`) until the end of the line (`$`). Putting it together gives us `\.[0-9]*$`.     
```bash
head processed_data/ABBABABA_concatenated.txt | sed "s/\.[0-9]*$//g"
```  

5) For adding the line of data, `sed` is not really the right tool for the job. Instead, we could use `cat`, `printf`, `echo`, `nano`, or etc. However, we could do it with `sed` if we really wanted to! One way we could do it is to have `sed` find the end (`$`) of the header line (`BABA$`), and replace it with a line break (`\n`) followed by the line we want to add. Don't forget to also replace the BABA part of the header that `sed` grabbed.  
```bash
head processed_data/ABBABABA_concatenated.txt | sed "s/BABA$/BABA\nchloromeros Ceratopipra_chloromeros_EKM123 InambariW 0.00163709 0.0573107 0.912345 0.000563951 3821.99 250.512 249.310/g"
```

We can put those separate find-and-replace actions together into one `sed` command by separating them with semicolons `; `, like this: `sed "s/text_to_find/text_to_replace_it_with/g; s/text_to_find2/text_to_replace_it_with2/g"`

Let's smoosh our 5 `sed` commands from above together:  
```bash
head processed_data/ABBABABA_concatenated.txt | sed "s/_//g; s/^/Population/g; s/\t/ /g; s/\.[0-9]*$//g; s/BABA$/BABA\nchloromeros Ceratopipra_chloromeros_EKM123 InambariW 0.00163709 0.0573107 0.912345 0.000563951 3821.99 250.512 249.310/g"
```  
Oops! That new line we added didn't have the correct changes made to it. `sed` does actions in the order you list. To have that newly added text properly edited, we should change the order of the actions that we ask for:  
```bash
head processed_data/ABBABABA_concatenated.txt | sed "s/BABA$/BABA\nchloromeros Ceratopipra_chloromeros_EKM123 InambariW 0.00163709 0.0573107 0.912345 0.000563951 3821.99 250.512 249.310/g; s/_//g; s/^/Population/g; s/\t/ /g; s/\.[0-9]*$//g"
```  
There - the command isn't particularly easy-to-read, but it does all the alterations our collaborator asked for, saving us from editing the file from hand (where we could easily make a typo).  

</details>  

### renaming files
`sed` alters the contents of a file, but can't alter filenames. Sometimes we may want to edit filenames en masse using find-and-replace the way that `sed` does for text. The command `rename` does this using much of the same syntax as `sed`. It does not come pre-installed with all versions of `bash`, but is the command to look for if you run into that task.  

### globbing
Globbing is sometimes mistaken for regex, but is a different pattern-matching system that is much more restricted. It is primarily used to pattern-match filenames on the command line. The most commonly-used symbol for globbing is the asterisk `*`, which, unlike in regex, is used as a wildcard in globbing. For example, `ls *vcf.gz` will list all vcf.gz files in your working directory, and `cat *.txt` will `cat` all .txt files in your working directory. Try a few glob patterns:  
```bash
#list all .txt files in any subdirectory of your current working directory
ls -lh */*txt

#list everything in your working directory (this also means listing the contents of directories in your current directory)
ls *

#look at files that start with A and end with t
head input_files/A*t
```

# bash variables

Variables are used for storing data. They will be remembered for the rest of your session/script, so you can store a value and then refer to it later. This comes in handy for a few different scenarios, for example:  
* storing a long line of text so you don't have to type it out again or clutter your code or worry about typos (eg, a long filepath)
* allowing code to be reused with different settings/inputs just by editing the variables
* looping through a bunch of samples/files and running the same commands on all of them

To set a variable, you use the syntax `name_of_variable=value_of_variable` (no spaces). For example, `num_lines=3`.  
To call a variable in a command, put a `$` in front of the name of the variable. For example: `head -n $num_lines processed_data/ABBABABA_concatenated.txt`. If the variable was assigned a value, that value will now be substituted by bash into the code. Note that unlike many coding languages, you don't have to worry about whether a bash variable is a numeric/character/etc; there are no datatypes.  
If you want to include whitespace in your variable (the value, not the variable name), wrap it in double quotes, otherwise bash will take the first word as the value for the variable and think the rest is supposed to be a new command. For example:  
```
Thing_to_echo="This is a sentence with spaces in it"
echo $Thing_to_echo

#in contrast, this would not work:
Thing_to_echo=This is a sentence with spaces in it
#produces an error
```

Variables can be a little finicky at times. If a variable contains any whitespace or special characters, it can cause unexpected things to happen when the code is run. To stop that from happening, it is good practice to wrap the variable in double quotes, like this: `head -n "$num_lines" processed_data/ABBABABA_concatenated.txt` or `echo "$Thing_to_echo"`. If there were no unexpected characters in your variable, the double quotes won't do anything (except make your code look a little more sparkly), but getting into the habit of using double quotes may eventually save you some headache.  

---

#### break

---

# Part 4: Loops

# for loops, while loops, if statements  
While often used for only very simple tasks, bash is a full programming language that includes the ability to write loops and evaluate "if" statements. These come in extremely handy in bioinformatics, especially when needing to do repetitive tasks with many samples/genes/etc.  

## loops logic  
If you have programmed in another programming language, you may already be familiar with the logic of loops. Loops allow you to repeat a given task across multiple iterations, possibly doing a slightly different thing in each iteration. Bash has a few different loops (`for`, `while`, `until`, `select`), but here we will focus on the two most useful in bioinformatics: `for` and `while`.  

A `for` loop takes a list of values, and then repeats a chunk of code once for each value in that list. That list could be a list of sample names, gene names, or iteration numbers, for example. This loop is useful when you know the complete list of things/numbers you want to iterate over.  

A `while` loop similarly repeats a chunk of code, but it does so for as long as a condition remains true. That condition could be many different things - a variable holding a certain value, for example. If the condition to exit the loop is never met, the loop will continue infinitely. A nifty use case for while loops in bioinformatics is to hold a list of samples/genes/etc in a text file, and have the loop read through the file, running the loop for every line item in the file, and stopping when it hits the end of the file.  

## for loops syntax
The syntax of a `for` loop goes like this: `for item in item1 item2 item3 ; do SOMETHING ; done`. (note the placement of the `;` symbols, do, and done). SOMETHING can be any command (or multiple commands), and item1/item2/item3 can be a list of any number of words or numbers.

Let's start simple, looping through a short list and just echoing out the name of each thing in our list:  
```bash
for gene in MC1R ND2 COII CYTB ; do echo "analyzing $gene" ; done
```
That command looped through each of the four genes (MC1R, ND2, COII, and CYTB), and executed `echo "analyzing $gene"` for each one. Note that we could name the items in our list anything we want; we could equally have run `for blueberry in MC1R ND2 COII CYTB ; do echo "analyzing $blueberry" ; done`. Note also that we could have listed out as many gene names as we want, separated by spaces - bash will keep reading through the list until it hits the ";" symbol.  

When running loops, we can do more than one command in each loop. To do more than one thing, separate subsequent commands with a `;` symbol.  
Let's add a command to check the length of a fasta file for each of our genes of interest. This is a dataset of DNA sequences from a group of seabirds. These files have a single header line that starts with a ">" symbol, and then have a DNA sequence on the next line.
A simple way we could check the length of these sequences could be to take our fasta file, remove the header (line(s) starting with ">"), delete linebreaks, and then count how many characters are left. We can build a pipeline to do that using `grep -v ">"` to remove the lines containing a ">" symbol, and `wc -c` to count characters.     
```bash
for gene in MC1R ND2 COII CYTB ; do echo "analyzing length of $gene" ; grep -v ">" gene_fastas/"$gene"_PAJA.fa | tr -d "\n" | wc -c ; done
```
Here we are introduced to a new command: `tr`. `tr` stands for "translate" and it is a handy tool that can do a number of things, one of which is to delete all instances of specific characters using the flag `-d` for "delete". `tr -d "\n"` deletes the line break character ("\n") that would otherwise be counted by `wc -c` (we don't want linebreaks counted when we are counting the length of our DNA sequence!  

Our command is getting a little long, so from here I will be breaking the code into multiple lines for readability. I am indenting with spaces, which just get ignored by bash (they are only for human readability/aesthetics). Make sure not to indent using tabs - tab characters get interpreted as autocomplete (depending on your bash version).   
```bash
for gene in MC1R ND2 COII CYTB ; do
   echo "analyzing length of $gene" 
   grep -v ">" gene_fastas/"$gene"_PAJA.fa | tr -d "\n" | wc -c
done
```
It is a matter of personal preference whether you prefer to write your loops on one line or indented across multiple lines; both do the same thing. If converting from a multiline loop back to a single line, remember to put the `;` symbols back separating each command ( a function that linebreaks are replacing in the multiline code).  

Now let's do a slightly more difficult task: counting the number of "A" nucleotides in each gene sequence. We can do that similar to the previous one: take our fasta file, remove the header with `grep -v`, delete everything except for the "A"'s using `tr -d`, and then count how many characters remain using `wc -c`.    
```bash
for gene in MC1R ND2 COII CYTB ; do
   echo "analyzing $gene"
   grep -v ">" gene_fastas/"$gene"_PAJA.fa | tr -d "\n" | wc -c
   grep -v ">" gene_fastas/"$gene"_PAJA.fa | tr -d -c "aA" | wc -c
done

#equivalent loop collapsed into one line:
#for gene in MC1R ND2 COII CYTB ; do echo "analyzing $gene" ; grep -v ">" gene_fastas/"$gene".fa | tr -d "\n" | wc -c ; grep -v ">" gene_fastas/"$gene".fa | tr -d -c "A" | wc -c ; done
```
Here we used the `tr` tool again. The `-c` flag means "complement", so the combo `-d -c` means "delete every character *except* things in this list (in our case, "A" or "a").

We can get more fancy by assigning the lengths and number of A's to variables within our loop. This can be done by enclosing a whole pipeline in `$()` - the output of the thing in the brackets can then be assigned to a variable, like this:  

```bash
for gene in MC1R ND2 COII CYTB ; do
   echo "analyzing $gene"
   length=$(grep -v ">" gene_fastas/"$gene"_PAJA.fa | tr -d "\n" | wc -c)
   num_As=$(grep -v ">" gene_fastas/"$gene"_PAJA.fa | tr -d -c "aA" | wc -c)
   echo "length of $gene is $length and number of A's is $num_As"
done

#equivalent loop collapsed into one line:
#for gene in MC1R ND2 COII CYTB ; do echo "analyzing $gene" ; length=$(grep -v ">" gene_fastas/"$gene".fa | tr -d "\n" | wc -c) ; num_As=$(grep -v ">" gene_fastas/"$gene".fa | tr -d -c "A" | wc -c) ; echo "length of $gene is $length and number of A's is $num_As" ; done
```
Being able to save things as variables inside of loops can allow us to make our pipelines more flexible, for example calculating something for every sample and then using that calculation as input for the next command (for example, calculating a different minimum sequencing depth to filter each sample).

Usually in bioinformatics, we don't want to be reading data off the terminal, we want it to be saving that data to a file that we can analyze later. Let's do that: we can use redirection (> or >>) to send things to a file. Don't forget to start the file of with a header if you need one!  
```bash
#start of a file with a header. Here we are using tabs as a separator.
printf "gene\tlength\tnum_As\n" > num_As.txt ;

#loop through our genes and append their data to the end of our file
for gene in MC1R ND2 COII CYTB ; do
   echo "analyzing $gene"
   printf "$gene\t" >> num_As.txt
   grep -v ">" gene_fastas/"$gene"_PAJA.fa | tr -d "\n" | wc -c | tr -d "\n" >> num_As.txt
   printf "\t" >> num_As.txt ; grep -v ">" gene_fastas/"$gene"_PAJA.fa | tr -d -c "aA" | wc -c >> num_As.txt
done

#equivalent loop collapsed into one line:
#for gene in MC1R ND2 COII CYTB ; do echo "analyzing $gene" ; printf "$gene\t" >> num_As.txt ; grep -v ">" gene_fastas/"$gene".fa | tr -d "\n" | wc -c | tr -d "\n" >> num_As.txt ; printf "\t" >> num_As.txt ; grep -v ">" gene_fastas/"$gene".fa | tr -d -c "A" | wc -c >> num_As.txt ; done
```
Notes on the code:  
* we needed to use printf "$gene\t" instead of echo -e "$gene\t" because echo adds a newline (line break) character to the end of what it prints, by default, while printf does not. If we used echo, we would have had to tell echo not to do that, or strip the newline off afterwards.  
* we had to include `tr -d "\n"` a second time after running `wc -c` to count gene length, because `wc` also by default has a newline character at the end of its output. We had to strip this off so that it didn't cause a linebreak in the middle of our line. We didn't strip the newline character off of the last `wc -c` command, because we do want to have a linebreak there, as that is the end of our data entry for that gene.  

Take a look at `num_As.txt` to see the results:  
```bash
cat num_As.txt
```  
How does it look? Does it look like the sort of file you could use for downstream analyses/visualizations?

Note this is not the most efficient way to complete this task, but it illustrates how we can accomplish bioinformatics tasks by stringing together simple bash tools.

## brace expansion
Another nifty trick that we can use to upgrade our loops (or other commands) is **brace expansion**. This is a shortcut for generating lists or repetitive text without needing to type everything out. A common use for this trick is to generate a range of numbers by specifying only the first and last number of a series. The syntax of this is to separate the two numbers by two dots (`..`) and surround them in curly brackets (`{}`). You can then insert the braces anywhere you want them to get expanded. Let's try some:  
```bash
echo {1..10}
echo {7..21}
```  
A handy time-saver that also eliminates the risk of a hard-to-spot typo.  

(Tip: if you are needing even more functionality that isn't being met with brace expansion (eg, using variables to specify the range of numbers), you could check out the command `seq`).  

A great use for brace expansion in bioinformatics pipelines is to use them with `for` loops to perform multiple iterations/replicates of a stochastic step.  
For example, let's subsample a list of genes by selecting only 10 random genes from a long list of genes. Perhaps we are running a computationally intensive analysis that can only handle 10 genes, or perhaps we need small samples of random data to build a null distribution to compare to some result (for example to calculate a p-value).  

---
<details>
  <summary>Side quest if you get here early</summary>
I made the list of genes in `input_data/genes.txt` by pulling all the tentative gene name abbreviations out of `input_data/Empidonax.gff`. Can you come up with a pipeline to do that?

Hint: the gene name abbreviations in this gff file are in the metadata (column 9) of entries for genes or mRNAs, where it says "Note=Similar to"...  
Here is an example of one of those lines, in this case for the gene OR14J1:  
```
Chr31_NC_045667.1_543077_574311 maker   gene    2192    3109    .       -       .       ID=Empaln_JTW165315097;Name=Empaln_JTW165315097;Alias=augustus_masked-Chr31_NC_045667.1_543077_574311-processed-gene-0.2;Dbxref=InterPro:-,InterPro:IPR000276,InterPro:IPR000725,InterPro:IPR017452,PANTHER:PTHR26452,PANTHER:PTHR26452:SF806,PRINTS:PR00237,PRINTS:PR00245,Pfam:PF13853,ProSiteProfiles:PS50262,SUPERFAMILY:SSF81321;Ontology_term=GO:0004930,GO:0004984,GO:0007186,GO:0016021;Note=Similar to OR14J1: Olfactory receptor 14J1 (Homo sapiens OX%3D9606);
```

Here is my solution:  
```bash
grep "Similar to" input_data/Empidonax.gff | sed "s/^.*Similar to //g; s/:.*$//g" | sort | uniq --ignore-case > input_data/genes.txt
```
That pulls out all lines that give a gene name (contain the phrase "Similar to"), then I delete the beginning of the line up to and including "Similar to ", then I delete everything after the ":" symbol that comes after the gene name, then I sort the list and keep only unique entries, while ignore upper vs lower case since that is variable among entries in this dataset.
</details>  

---

One way to get a random sample from a list is to shuffle our list with `sort -R` (sort randomly) and then take the first 10 lines. Let's do that:  
`sort -R input_data/genes.txt | head -n 10`
(Note: a nice alternative for shuffling lines is the command `shuf`, which comes with many versions of bash, though not on Macs)  

For many cases of subsampling, we actually need multiple iterations (eg, checking for consistency between replicates or building up a null distribution). We can use a `for` loop with brace expansion to quickly and easily generate as many replicates as we would like.  

```bash
mkdir -p random_genes  
for iteration in {1..10} ; do sort -R input_data/genes.txt | head -n 10 > random_genes/random_genes."$iteration".txt ; done
```
  
That should have made ten files each containing a list of ten random genes - check them out: `ls random_genes`  
Let's look at the first line of each file we just made:  
```bash
for iteration in {1..10} ; do
   printf "the first gene is: "
   head -n 1 random_genes/random_genes."$iteration".txt
done

#equivalent loop collapsed into one line:
#for iteration in {1..10} ; do printf "the first gene is: " ; head -n 1 random_genes/random_genes."$iteration".txt ; done
```

## nested loops
We can also put loops inside of other loops! This allows us to iterate over multiple things at once. For example, maybe we need to run 10 iterations each for 10 different genes each for 10 samples. Or, perhaps we want to run a program while testing combinations of 3 different settings for one parameter and 2 different settings for another parameter, with 5 replicates per combo.  
Nesting loops is simple; just put a loop in the middle of another loop. Make sure that you include the `do ; done` syntax for each loop. If you make a mistake with the syntax, usually nothing will happen - bash will stay waiting for you to complete typing the loop (press ctrl-c to cancel).   
```bash
for sample in sample1 sample2 sample3 ; do
   for gene in MC1R ND2 COII CYTB ; do
      for iteration in {1..3} ; do
         echo "iteration $iteration for gene $gene of $sample"
      done
   done
done
#equivalent loop collapsed into one line:
#for sample in sample1 sample2 sample3 ; do for gene in MC1R ND2 COII CYTB ; do for iteration in {1..3} ; do echo "iteration $iteration for gene $gene of $sample" ; done ; done ; done
```  

Note the order - bash loops through the innermost loop before changing the value of the next loop (it goes through all the iterations of sample1 MC1R before moving on to ND2, and completes all the genes of sample1 before moving on to the first iteration of sample2. If we change the order of the loops, it will change the order of the iterations.

```bash
for gene in MC1R ND2 COII CYTB ; do
   for iteration in {1..3} ; do
      for sample in sample1 sample2 sample3 ; do
         echo "iteration $iteration for gene $gene of $sample"
      done
   done
done

#equivalent loop collapsed into one line:
#for gene in MC1R ND2 COII CYTB ; do for iteration in {1..3} ; do for sample in sample1 sample2 sample3 ; do echo "iteration $iteration for gene $gene of $sample" ; done ; done ; done
```  
Now, it does iteration 1 of MC1R for all samples before moving on to iteration 2.

Let's put nested loops to use. One task we may sometimes have to do in bioinformatics is concatenating DNA sequences stored in separate files. Perhaps we want to make a phylogeny, and need a single DNA sequence alignment with multiple species, but our DNA sequences are scattered across separate files, with each gene sequence of each sample stored in separate files. We could open each file one-at-a-time, copy-pasting the sequences into a new text file, but what if we make a mistake? What if we have hundreds of files and are short on time? What if we realize later that we want to exclude a gene, and need to redo the whole task? To be faster, more reproducible, and avoid typos, we can easily do this on the command line.  
We can first break down what we need to do. For each gene of each species, we need to open the sequence file and grab the DNA sequence. This is usually stored in fasta format, which contains a header (that starts with ">") followed by a line (or lines) of DNA sequence, like this:
```
>example_sample
ATGGAACACTCATACAAGATGATGATACATCATCATAGATGTGTNNTTGATATA
ATAATCAGACGACGCTATTAGACNNNTTTTGATATGAAAGGGCCGCGATTTTGA
```
Then we need to paste this DNA sequence into a new file. We need that new file to contain a fasta header for each sample, and then have a line of DNA sequence with each of our genes back-to-back in the same order. (Let's assume that this is our data, and we already know that our files contain DNA sequence that is homologous and properly aligned across all samples, so we can concatenate the files without worries).  

This loop will be a little more complicated, so let's spell it out in words before writing the loop:  
1) for each sample:  
2) make a fasta header entry with the sample name in the new file. Fasta headers need to start with ">"  and we will need a linebreak at the end of the header.  
3) for each gene in that sample:  
4) open the gene fasta file for that sample, and remove the fasta header and line breaks to leave just the DNA sequence.  
5) paste that DNA sequence into the new file. Don't put any linebreaks after the gene, we want our gene sequences to be concatenated with no breaks between them.  
6) after pasting the very last gene for a sample, add a linebreak before moving on to the next sample

Now let's put that into bash code. In this example, we have 4 samples (LTJA, PAJA, GRSK, and CHSK), and 4 genes (MC1R, ND2, COII, and CYTB). This is real data from seabirds: Long-tailed Jaeger, Parasitic Jaeger, Great Skua, and Chilean Skua - part of a genomic dataset used to assess the relationships between those species. 

```bash
for sample in LTJA PAJA GRSK CHSK ; do
   echo ">$sample" >> concatenated_data.fasta
      for gene in MC1R ND2 COII CYTB ; do
         grep -v ">" gene_fastas/"$gene"_"$sample".fa | tr -d "\n" >> concatenated_data.fasta
      done
   printf "\n" >> concatenated_data.fasta
done

#equivalent loop collapsed into one line:
#for sample in LTJA PAJA GRSK CHSK ; do echo ">$sample" >> concatenated_data.fasta ; for gene in MC1R ND2 COII CYTB ; do grep -v ">" "$gene"_"$sample".fasta | tr -d "\n" >> concatenated_data.fasta ; done ; printf "\n" >> concatenated_data.fasta ; done
```
Let's take a look at `concatenated_data.fasta`. Ready to open in a sequence alignment viewer or to build a phylogenetic tree with!  

One thing to note: if we were to run the above code twice by accident, it would happily append a second copy of everything to `concatenated_data.fasta` without any easy way for us to realize what happened (perhaps until we get out final result and realize there are twice as many sequences in our tree than expected). When running code that builds files with `>>` like that, we either need to be extra careful not to accidentally run things twice (perhaps running a sanity check like counting sequences before moving on), or build in a fail-safe. For example, a fail-safe could be adding `rm` before the loop to get rid of any existing copies of `concatenated_data.fasta` before continuing (or clobbering it with `>`), or using an `if` statement to check that the file doesn't already exist (described below).  

## while loops

The other handy type of loop is **while loops**. These use very similar `do ... ; done` syntax, but instead of feeding them an explicit list of things to iterate over, they will check whether a condition is met at the start of each iteration, and stop only once that condition is met. A very common usage is to store a list of things to loop through, and loop through the lines of the file with a `while` loop, the exit condition being hitting the end of the file.  

Let's start with a very simple example, with samples.txt containing a list of 4 samples. Take a look: `cat samples.txt`.  
```
LTJA
PAJA
GRSK
CHSK
```
Let's build a loop using this file:
```bash
cat samples.txt | while read sample ; do echo "Now analyzing $sample" ; done
```  
`read` will go through the file line-by-line in each loop iteration, stopping the `while` loop when it hits the end of the file.  
(Note - I have used a slightly less efficient syntax here, using `cat` to read the file. This is technically unnecessary; instead the file can be given to bash through stdin, like this: `while read sample ; do echo "Now analyzing $sample" ; done < samples.txt`. I used the slightly less efficient version as it is a little easier to read. If you were to run a huge number of while loops, it would be better to use the more efficient syntax).  

Note that as in `for` loops, we can name our variable anything we want:  
`cat samples.txt | while read blueberry ; do echo "Now analyzing $blueberry" ; done`  

Let's repeat our gene-concatenating example that we did with `for` using `while` loops instead. First, let's make a file listing all the genes that we want.
To do that, we will need to make a list of all the genes we need to concatenate. There are multiple ways we could do this, for example:  
```bash
#a safe way, but which requires you to type out all the gene names
for gene in MC1R ND2 COII CYTB ; do echo "$gene" >> genes_to_loop.txt ; done

#a hack that technically works, but is vulnerable to breaking if ls finds something you weren't expecting.
ls gene_fastas/*_LTJA.fa | grep -v "allgenes" | sed "s|gene_fastas/||g; s|_LTJA.fa||g" > genes_to_loop.txt

#a hack that works because we happen to have a file with all the gene names in it, we just needed to extract them from the fasta headers and fix the formatting
#grep ">" sample1_allgenes.fasta | sed "s/>//g" > genes_to_loop.txt
```  
We could also have written the file ourselves using `nano genes_to_loop.txt` or `cat > genes_to_loop.txt`.  

Now let's write our loop. Recall the `for` loop version was: `for sample in sample1 sample2 sample3 ; do echo ">$sample" >> concatenated_data.fasta ; for gene in MC1R ND2 COII CYTB ; do grep -v ">" "$gene"_"$sample".fa | tr -d "\n" >> concatenated_data.fasta ; done ; printf "\n" >> concatenated_data.fasta ; done`
Here is the `while` loop version:  
```bash
cat samples.txt | while read sample ; do
   echo ">$sample" >> concatenated_data.fasta
   cat genes_to_loop.txt | while read gene ; do
      grep -v ">" gene_fastas/"$gene"_"$sample".fa | tr -d "\n" >> concatenated_data.fasta
   done
   printf "\n" >> concatenated_data.fasta
done

#equivalent loop collapsed into one line:
#cat samples.txt | while read sample ; do echo ">$sample" >> concatenated_data.fasta ; cat genes_to_loop.txt | while read gene ; do grep -v ">" "$gene"_"$sample".fasta | tr -d "\n" >> concatenated_data.fasta ; done ; printf "\n" >> concatenated_data.fasta ; done
```  
Which syntax do you prefer? The `for` loop or the `while` loop?  
In general, when you just have a few things to loop through, it makes more sense to write them out as `for` loops. When you have a long list of samples/genes/etc and you want your pipeline to be easily reused, it can be convenient to store sample/gene/etc names in a file and use the `while` loop trick instead.  

One thing that you can do with `while read` that you can't do easily with `for` loops is to have `read` parse multiple variables on a line, allowing you to do slightly different things to each sample. By default, `read` reads lines as space-separated lists of variables. For example, let's look at `samples_metadata.txt`. 
```
sample1 referenceA
sample2 referenceA
sample3 referenceB
```
We can have `read` store the two columns separately, so that we can put both variables into our code.  

First, check the behaviour of `read` when we don't tell it about our two columns:  
```bash
cat samples_metadata.txt | while read sample ; do echo "Now analyzing $sample." ; done
```

We can simply list another variable name, and `read` will interpret the two space-separated words as separate variables.   
```bash
cat samples_metadata.txt | while read sample reference ; do echo "Now analyzing $sample using $reference"; done
``` 
You can repeat this with as many space-separated variables as you wish. This is handy when you need to loop through different samples/genes/iterations/etc while using slightly different settings for each one, for example:  
* mapping different samples to different reference genomes
* dealing with X/Y or Z/W chromosomes as haploid vs diploid for different samples
* using different sequencing depth filters for different samples
* creating different datasets with different filtering stringencies for different analyses
* testing out several combinations of parameter settings when you don't have computational resources to test every possible combo  

Before moving on, it's important to note that our `while` loops here are working by reading through very basic and cleanly-formatted text files, for which we know the contents and which we can confidently use knowing there are no unexpected whitespaces in sample names and we didn't use any backslashes in our sample names. Here are some notes for things you may run into:  
* if you need backslashes, use `-r`, otherwise `read` will interpret them as special characters. For example: `cat samples.txt | while read -r sample ; do echo "Now analyzing $sample" ; done`  
* if you have multiple variables per line and are using something other than a space to separate them (especially if you have any spaces in your variables), tell bash what the delimiter is using `IFS=` ("internal field separator"). For example, to specify your file is tab-delimited (`\t`), you would run `cat samples.txt | while IFS=$'\t' read sample reference ; do echo "Now mapping $sample to $reference" ; done`  
* if you made the text file using Excel or another rich text editor, delete the invisible "carriage return" line endings from the file by running it through `tr -d '\r'`, otherwise `read` will not parse it properly.  

## if statements

One more core piece of bash syntax is the `if` statement. Like other programming languages, `if` statements check whether a condition is true before executing the command. The syntax looks like: `if [ condition ] ; then command ; fi` (substituting "condition" and "command").  

A very common usage in bash is to check whether a file already exists before proceeding. `-e` in an `if` statement condition asks whether a file exists:  

```bash
if [ -e samples.txt ] ; then echo "Yes, samples.txt exists" ; fi  
if [ -e abcde.txt ] ; then echo "Yes, abcde.txt exists" ; fi # this should do nothing, assuming you did not create `abcde.txt`.  
```

We can also do the opposite - ask whether a file *doesn't* exist. To negate a condition, we can use a `!` symbol, like this:  
```bash
if [ ! -e samples.txt ] ; then echo "No, samples.txt does not exist" ; fi # this should do nothing, as `samples.txt` should exist.  
if [ ! -e abcde.txt ] ; then echo "No, abcde.txt does not exist" ; fi
```   

This can be a handy safety measure to avoid overwriting ("clobbering") an especially valuable file that took a long time to make - when built into an `if` statement, the command will happily exit without overwriting your file if you accidentally paste it into the command line.  
for example: 
```bash
if [ ! -e blueberry.txt ] ; then echo "blueberry" > blueberry.txt ; fi
```   
This will only write `blueberry.txt` if it doesn't already exist. That would be handy if `blueberry.txt` took a week to write and we don't want to overwrite it if we ran that command by accident. You can safely run that command as many times as you like and it will only modify `blueberry.txt` the first time (you can verify the timestamp with `ls -l`).   

This is also very handy if we aren't sure whether a file already exists, and we only want to make it once. For example, when mapping samples to a reference genome, we might want to check whether the reference genome is already indexed, and only index it if it is not already indexed:  

```bash
cat samples_metadata.txt | while read sample reference ; do
   if [ ! -e "$reference"_index.txt ] ; then
      echo "preparing $reference" ; printf "" > "$reference"_index.txt
   fi
   echo "mapping $sample to $reference"
done

#equivalent loop collapsed into one line:
#cat samples_metadata.txt | while read sample reference ; do if [ ! -e "$reference"_index.txt ] ; then echo "preparing $reference" ; printf "" > "$reference"_index.txt ; fi ; echo "mapping $sample to $reference" ; done
```
(this is an imaginary example to give you the idea, this command of course isn't actually indexing or mapping anything)  

# gnu Parallel
So far we have looked at using loops to run a potentially large number of repetitive commands. These loops run one iteration at a time, only moving on to the next sample/gene/iteration once the previous has complete. Sometimes this is important, such as when writing things to a file in a particular order. In other cases however, it is a waste of time - when it doesn't matter the order that things are done, we could save potentially weeks of waiting by making our samples/genes/iterations/etc run at the same time instead of one-after-the-other. This is the case when a computer has multiple **cores/threads**. In brief, A computer core (CPU core) is the hardware that actually does the computing. When a computer has multiple cores (as almost any machine you interact with will), it can compute multiple different things at once. The term **threads** is often used interchangeably, a thread is essentially a unit of work that a CPU core can do. Some cores only do 1 thread of work (so the number of threads equals the number of cores), while some cores can "multitask" and work on 2 threads at once (so the number of threads is equal to double the number of cores). Essentially, the number of threads is the maximum number of tasks that you can get the computer to work on at a time.  

When we run a **single-threaded** command (as all of the previous examples were), everything is done on only one thread - all the other available threads are sitting idly by. To be more efficient when running loops, we could instead have the other iterations of our loop worked on simultaneously by other threads. This can sometimes add up to enormous time savings! For example, if it takes an hour to map a sample to a reference genome and we have 24 samples to map, running them using a simple while/for loop one sample at a time would take 24 hours to map all samples. Instead, if we have 24 threads available and map all of our samples at once on different threads, we could have them all done in 1 hour! Using multiple threads at once is called **multithreading** or running things in **parallel**.   

There are many ways we can accomplish that. Many bioinformatics programs have multithreading built in, with the program including a flag asking how many threads we want it to use - handy when we have just one command that we want done faster. When we have *multiple* commands to do at the same time, we could copy-paste them into separate terminals to run at the same time, but that would be inconvenient and annoying. Instead we can use a tool that automatically manages running things in parallel - one popular option is Gnu `parallel`. `parallel` doesn't come with bash, instead it is a separate program that needs to be installed.   

### Installing Gnu parallel
To check whether you have `parallel` installed, try running the command `parallel --version` on the command line. If it is installed, you will get a message that tells you about the version that you have installed. If instead you get the message "command not found", then it is not installed.  

UBC Note: if you are using the UBC Zoology cluster, `parallel` is not installed on the login ("files") node, but it is installed on the other nodes (flex/mank01, mank03, mank04).  
If you are using ARC Sockeye, you can load `parallel` as a module like this:  
```bash
module load intel-oneapi-compilers/2023.1.0 #prerequisite module for parallel to load
module load parallel/20220522 #loads Gnu parallel
parallel --version #check it works
#if you are on a different related HPC cluster or you want to see what other versions of parallel are available, you can run:
#module spider parallel
```

If you need to install `parallel` there are a few options:  
* if you are the administrator of a computer/server running (Ubuntu) Linux, you can run `sudo apt update && sudo apt install parallel` (or ask your administrator to do that)  
* if you are on a Mac, you can run `brew install parallel` (if you have Homebrew)  
* if you use Conda, you can do `conda install -c conda-forge parallel`
* if you use micromamba, you can do `micromamba install -c conda-forge parallel`
* if you are on a shared server and don't have admin access or conda, it takes a few more steps. You can install it locally on your account like this:
```bash
#cd into the directory where you want to download parallel

#download the file for the latest version of parallel
wget https://ftpmirror.gnu.org/parallel/parallel-latest.tar.bz2

#decompress the tar file containing parallel
tar -xjf parallel-latest.tar.bz2

#enter the directory for parallel
cd parallel-20261122 #the version number will eventually change, edit to match the version you have downloaded if needed

#install it. This command will install it into your personal $HOME folder as a workaround for not having admin privileges. If you would like it installed elsewhere, replace $HOME with the full path to the directory where you want it to get installed. For example, I usually install things into the folder they came in, within a programs directory where I download all programs, so I would modify $HOME to instead be /home/elsemikkelsen/0_PROGRAMS/parallel-20261122
./configure --prefix=$HOME && make && make install

#check the installation worked:
$HOME/bin/parallel --version #replace $HOME with the path to the folder where you installed it, if you installed it somewhere different

#or, add $HOME/bin/ to your PATH to be able to run parallel without typing $HOME/bin/ every time:
PATH=$PATH:$HOME/bin #you will need to run this every time you start a new Terminal session (unless you add it to your ~/.bashrc or ~/.bash_profile file, which is beyond the scope of this tutorial)
parallel --version #check it works
```

## Using parallel

The logic behind setting up a `parallel` run is similar to the `while read` loops - we need a file listing a bunch of values to loop over (samples/genes/iterations/etc), and give that to `parallel` along with the command we want to run, and `parallel` will propagate our values into the command, generating one command for each of them, and then manage those commands by feeding them to any free threads (one command per thread), either using all threads on our computer or sticking to a set number that we tell it to use. If there are more commands than threads, `parallel` will hold the extra commands back, feeding them to a thread as soon as an earlier command finishes and a thread becomes available. 

The syntax looks like this:  

```bash
cat samples.txt | parallel echo "processing {}"
```

In that command, we opened `samples.txt` with `cat` and then sent that list to `parallel` through standard input. `parallel` sees each line as a separate value to iterate over, and generates separate commands for each, dropping them into the `{}` in the command `echo "processing {}"`. It then runs all of those commands at the same time. 

An alternative syntax looks like this:  

```bash
parallel echo "processing {}" :::: samples.txt

#or this:  

parallel echo "processing {}" ::: sample1 sample2 sample3
```

In those cases, we give our inputs at the end of the command - if they are listed in a file, we use four colons (`::::`) followed by the filename. If we instead want to write them out, we use three colons (`:::`) followed by a space-separated list. Each of those three syntaxes produces the same result, so it is a matter of convenience or personal preference which you would like to use.  

Let's go back to an earlier task - counting the number of A's in a DNA sequence. Let's count the number of A's in the fasta-format DNA sequences of ND2 for our four samples in parallel. Before we do that, there are a few more rules to know. When we want to give parallel a longer command that includes special bash characters like `|` or `>`, we need to enclose those characters in single quotes (eg, `'|'`, `'>'`) so that bash will know they belong to the `parallel` command. The easiest way to do this is to just wrap the entire `parallel` command in single quotes as a habit, like this:      
```bash
cat samples.txt | parallel 'echo "processing {}"'
```
(when we don't need them, those single quotes will just have no effect)  

Here is our A-counting code from above modified to work in parallel. We wrapped the whole command in `''` single quotes, and we replaced our sample name with the variable placeholder `{}`.  
```bash
cat samples.txt | parallel 'echo "analyzing ND2 from {}" ; num_As=$(grep -v ">" gene_fastas/ND2_{}.fa | tr -d -c "aA" | wc -c) ; echo "The number of As in ND2 of {} is $num_As"'  
```

Parallel can also take multiple lists, propagating a command with every pairwise combination of those lists. To do this, specify where each variable should go using `{1}` and `{2}` to specify the first and second variable respectively. These can either be given in separate lists using `:::` or `::::` to feed them in, in which case `{1}` vs `{2}` will depend on the order you list them in, or they can be separate columns in a single file, in which case `{1}` vs `{2}` depends on the order of the columns. Let's try it:  

```bash
parallel echo "processing gene {2} from sample {1}" :::: samples.txt :::: genes_to_loop.txt

#or

parallel echo "processing gene {2} from sample {1}" ::: sample1 sample2 sample3 ::: MC1R ND2 COII CYTB
```

If we want to have `parallel` read multiple variables from the same file, the syntax is a little different. Parallel will read each line, seeing each column as a separate variable. Note that instead of creating all possible combinations of the variables, `parallel` will only use the combinations specified in your file (one per line). For it to interpret columns as separate variables, we will also need to tell `parallel` what the column separator is using the `--colsep` flag.  

Let's create a fast and easy file with 2 columns by pasting our `samples.txt` and `genes_to_loop.txt` files together, keeping only the first three lines, like this:
```bash
paste samples.txt genes_to_loop.txt | head -n 3
```
Then, let's give this to parallel. In this case, the columns are separated by tabs, which we tell parallel using `--colsep "\t"` (if our columns were space separated, we would say `--colsep " "`).   

```bash
paste samples.txt genes_to_loop.txt | head -n 3 | parallel --colsep "\t" echo "processing gene {2} from sample {1}"
```
Unlike previous commands which created all possible combos of genes and samples, that only ran the three combos that correspond to the three lines of input that we have `parallel`.  

Now let's use this to count the A's in all genes of all samples now.  

```bash
parallel 'echo "analyzing gene {2} from {1}" ; num_As=$(grep -v ">" gene_fastas/{2}_{1}.fa | tr -d -c "aA" | wc -c) ; echo "The number of As in {2} of {1} is $num_As"' ::: PAJA LTJA GRSK CHSK ::: MC1R ND2 COII CYTB
```  

Just for fun, let's have it repeat each of those tasks three times. (Maybe we are running a stochastic task that needs to be done multiple times). Let's use brace expansion to generate the list `1 2 3` to be our iteration numbers.

```bash
parallel 'echo "analyzing gene {2} from {1}" ; num_As=$(grep -v ">" gene_fastas/{2}_{1}.fa | tr -d -c "aA" | wc -c) ; echo "The number of As in {2} of {1} in iteration {3} is $num_As"' ::: PAJA LTJA GRSK CHSK ::: MC1R ND2 COII CYTB ::: {1..3}
```  

The number of tasks that we ask `parallel` to do can get very large, especially when dealing with potentially hundreds of samples or thousands of sequences. Often, the number of commands `parallel` generates can exceed the number of threads that the computer has. By default, `parallel` will use all of them, starting a new command as soon as an earlier one finishes, so that all threads are being used. When running large numbers of commands that take a long time, this can mean that the whole server is occupied for a while, which can be annoying if you want to do a few things on the side while waiting, or if you are sharing the server. It can also be hard on your computer's hardware to have all the CPU cores running with back-to-back commands for a long time with no cooldown. To alleviate that, you can tell `parallel` how many threads to use using the `--jobs` flag. 

For example, if we want to run a max of 5 things at a time, we can use `--jobs 5`:  
```bash
parallel --jobs 5 echo "processing gene {2} from sample {1}" ::: sample1 sample2 sample3 ::: MC1R ND2 COII CYTB
```
This can of course make it finish slower if you are letting it use fewer threads than the max possible, but it is often necessary for the sake of other users and our computer's longevity.  
Note: `--jobs` tells `parallel` how many things to run at once, not how many threads total to use - `parallel` doesn't know how many threads a given command is going to use. For simple cases like the ones we went through, each command is only using one thread so `--jobs` ends up equal to the number of threads that will be used. When running programs that use more threads in a single command, you may need to lower `--jobs` if you want any threads to remain free.

A few more notes:  
* since `parallel` often needs us to wrap our commands in single quotes (`'`), this can become a problem when a command wants us to include quotes. Sometimes we can get around this by using double quotes instead of single quotes (for example, instead of `echo 'test' | sed 's/test/blue berry/g'`, switch to `echo "test" | sed "s/test/blue berry/g"`. Other times when we really need *single* quotes in our commands, we can use the somewhat clunky syntax `'\''` as a drop-in for `'` which will make it through.  
For example, this would fail due to interference of the `'`'s:  
`parallel 'echo {} | sed 's/apple/blue berry/g'' ::: apple apple_pie apple_tree`  
This works, replacing the `'`'s around the sed command with `'\''`, though the code doesn't look very pretty:  
`parallel 'echo {} | sed '\''s/apple/blue berry/g'\''' ::: apple apple_pie apple_tree`  
A little clunky, and something you don't often have to do, but sometimes comes up with building bioinformatics pipelines.  

As pipelines get complex, gnu parallel commands can be easy to break, and tracking down errors can get difficult. Something that can help enormously when troubleshooting is the `--dry-run` flag, which causes `parallel` to print out a list of all the commands that it would run, without running them. This can let you check that `parallel` is interpreting things the way you intend.  

For example, run:  
```bash
parallel --dry-run 'echo {} | sed 's/apple/blue berry/g'' ::: apple apple_pie apple_tree
```    
We can then dissect the code `echo apple | sed s/apple/blue berry/g` and find that it is missing the quotes inside of the `sed` code, even though those were included in what we originally wrote. This reveals to us that `parallel` is not seeing those single quotes (bash strips them out before handing that code to `parallel`). Much easier to troubleshoot than trying to figure out why we are getting the error `unescaped newline inside substitute pattern` without seeing how parallel is interpreting our code.  

## time

When evaluating alternate ways of doing things or running long commands, it is often useful to know exactly how long a command took. We can do this using the `time` command. The `time` command can be placed before any command, and once that command is done, it will print out the timing (without otherwise interfering with the command). 

Let's try it:  
```bash
time echo "how long does this command take??"  
```
That will print out three numbers, `real`, `user`, and `sys`. The two we are most concerned with usually are `real` - the actual amount of time the command took (the "wall time") - and `user` time which is more-or-less the amount of CPU time our computer spent doing the command, summed across all threads that were used. When running multithreaded/parallel commands, `user` time can be much higher than `real` time, if the multithreading was done efficiently. (For example, if using 10 threads, `user` time can be a maximum of ~10 times higher than `real` time if done with maximum possible efficiency). 
We may want to collect these times for a few reasons:  
* to evaluate how efficiently our commands are using multiple threads  
* to remind ourselves how long a command took for future planning  
* to compare the speed of alternative methods  
* to brag about how long something took (or how fast our code is)  

Let's use `time` to compare the speed of our `parallel` command, `while` loop, and `for` loop.  

parallel:  
```bash
time parallel 'echo "analyzing gene {2} from {1}" ; num_As=$(grep -v ">" gene_fastas/{1}_{2}.fasta | tr -d -c "A" | wc -c) ; echo "The number of As in {2} of {1} is $num_As"' ::: sample1 sample2 sample3 ::: MC1R ND2 COII CYTB  
```
for loop:  
```bash
time for sample in sample1 sample2 sample3 ; do for gene in MC1R ND2 COII CYTB ; do echo "analyzing gene $gene from $sample" ; num_As=$(grep -v ">" gene_fastas/"$sample"_"$gene".fasta | tr -d -c "A" | wc -c) ; echo "The number of As in $gene of $sample is $num_As" ; done ; done  
```
while loop:  
```bash
time cat samples.txt | while read sample ; do cat genes_to_loop.txt | while read gene ; do echo "analyzing gene $gene from $sample" ; num_As=$(grep -v ">" gene_fastas/"$sample"_"$gene".fasta | tr -d -c "A" | wc -c) ; echo "The number of As in $gene of $sample is $num_As" ; done ; done  
```
Which one was fastest? When running a small number of very fast commands, the difference is often negligible (and the overhead time cost of setting up `parallel` can even make it slower than a `for` loop), but when dealing with heavier tasks it can save you weeks of waiting time.  

## htop

When using multiple threads, it is important to know how many threads our computer has, and how many are free. We can monitor this with the command `htop`. Running `htop` will take you to a screen that shows a series of bars at the top, and a list of processes on the lower half. The bars at the top represent each of your computer's threads, and the percentage shown in each bar tells you how much they are being used at the moment. This tells you how many threads you have, and how many are available for you to use.

[image of a htop showing heavy usage]

[image of htop showing minimal usage]

Another bar below the threads shows how much of your computer's memory is being used. If most of the memory is being used, the computer may slow. Many heavy bioinformatics programs let you specify how much memory they are allowed to use, to avoid that risk.  

Beneath that is a list of all the commands that are being run at the moment - this includes commands being run by you through the terminal, and other things that are happening in the computer.  

To exit `htop`, press `q` for "quit".

---

#### break

---

# awk

One popular and versatile command in bioinformatics is `awk`. `awk` is a programming language designed for efficiently processing text files, running pattern matching, and manipulating lines of text. Being a complete programming language, you could take a whole course on `awk`. Here, we will only scratch the surface with some examples to give you an idea of what it can be used for.

This Swiss-army-knife of a program can be used to solve many bioinformatics tasks, particularly those that involve processing text line-by-line while doing some small tasks on each line. This could be filtering data, calculating statistics, performing arithmetic on columns, converting between file formats, etc. When you need to do some text editing and can't find an existing program that does exactly what you need, there is usually a way to program it in `awk`. 

While awk theoretically *could* do anything (being a complete programming language), there are times it is useful and times when it is not the best tool for the job. For more complex tasks, other languages like python may be a better tool for the job, and for very heavy tasks, a more efficient language like `C` may be a better choice. However, since so many bioinformatics tasks involve relatively simple manipulations of column-based text files, `awk` remains a popular and convenient option.  

`awk` commands are formatted like this: `awk 'pattern {action}'`. `awk` goes through text files one line at a time, checks whether the line matches a pattern, and then performs an action if it does. If the pattern is not specified, it will do the action to every line.

Let's go through some examples. One action that `awk` can do is print, which simply prints something to standard output.
```bash
head processed_data/ABBABABA_concatenated.txt | awk '{ print }'
```
That didn't do anything interesting - `awk` read each line and then printed it out as-is.  
One useful thing `awk` can do is to read and manipulate columns. In `awk`, columns are referred to as "fields" separated by "field-separators) (whitespace by default). We can refer to specific fields in awk using numbers and `$` symbols; `$1` refers to column 1, `$2` refers to column 2, etc. (Unlike some other programming languages, `awk` is 1-based, meaning the first column is $1, not $0. In awk `$0` refers to the whole line together).
```bash
#we can tell it to print specific columns
head processed_data/ABBABABA_concatenated.txt | awk '{ print $1}'

#we can tell it to print multiple columns
head processed_data/ABBABABA_concatenated.txt | awk '{ print $1 $2 $5}'

#we can change the order of columns
head processed_data/ABBABABA_concatenated.txt | awk '{ print $2 $5 $1}'
```
The output of the above doesn't look very good unformatted, with columns squished together. We can make it look better by improving the formatting. By default, `awk print` takes a comma-separated list of things and prints it with space separating the things in the list. The things in the list can include columns, arithmetic, strings, etc. 
```bash
#separating the list with commas makes print output them as separate space-delimited columns
head processed_data/ABBABABA_concatenated.txt | awk '{ print $2, $5, $1}'

#we can add strings of text, surrounded by quotes
head processed_data/ABBABABA_concatenated.txt | awk '{ print "Sample_"$2, "00000"$8, $9"000000", "test_text"}'

#we can do arithmetic
head processed_data/ABBABABA_concatenated.txt | awk '{ print $2, $8-$9}'
```

Let's do something more useful. Our file `processed_data/ABBABABA_concatenated.txt` contains reported estimates of a statistic called *D*, which is often used to estimate whether two populations have undergone hybrid introgression. This is calculated using counts of "ABBA" and "BABA" sites. Let's recalculate *D* ourselves using the reported values of "ABBA" and "BABA" to make sure that everything lines up. The formula for *D* is (ABBA-BABA)/(ABBA+BABA), and these counts are stored in column 9 and column 10 of our file. Luckily, we can do this addition/subtraction and division right in `awk`.   
```bash
#remind yourself of the columns in this file
head processed_data/ABBABABA_concatenated.txt

#compare the reported estimates of D in column 4 to our calculations based on columns 9 and 10
tail processed_data/ABBABABA_concatenated.txt | awk '{ print "reported value is: "$4, "our calculation is: "($9-$10)/($10+$9)}'

```

So far, we have not added any conditions, and so by default `awk` performs the action on every line. We can add conditions so that awk will filter our lines for us. These conditions can be text pattern matching (eg, using regular expressions), asking whether a number is greater than (`>`), or less than (`<`) a certain value, or asking whether a column is equal to (`==`) something.  

Let's try some:  
1) filter for records with a Z-score greater than 1.96
2) filter for records where P3 is AtlanticForest
3) filter for records where *D* has a negative value
4) filter for records where ABBA is greater than BBAA (where phylogenetic assumptions are violated...)

```bash
head -n 50 processed_data/ABBABABA_concatenated.txt | awk '$5>1.96 { print }'
cat processed_data/ABBABABA_concatenated.txt | awk '$3=="AtlanticForest" { print }'
head -n 50 processed_data/ABBABABA_concatenated.txt | awk '$4<0 { print }'
cat processed_data/ABBABABA_concatenated.txt | awk '$9>$8 { print }'
```
Side note: you do not have to run `cat` to pipe a file into `awk`. I have written the simple examples this way to portray `awk` embedded in a pipeline. `awk` can read files on its own like this: `awk '$9>$8 { print}' processed_data/ABBABABA_concatenated.txt`.  
Side side note: you do not actually have to include `{ print }` in the commands above; when the `{}` action item is missing, it defaults to print. I have included it to make the structure of an `awk` command more clear.

We can use regex pattern-matching in our `awk` pattern using the tilde operator `~`. It will check whether the regex to the right of the `~` is included in the line/column:
```bash
#column3 is InambariW or InambariE
cat processed_data/ABBABABA_concatenated.txt | awk '$3 ~ /Inambari[WE]/ { print }'

#column 2 contains "Ceratopipra_erythrocephala_B" followed by either 2 or 3
cat processed_data/ABBABABA_concatenated.txt | awk '$2 ~ /Ceratopipra_erythrocephala_B[23]/ { print }'

#column 10 contains a number that ends in ".943"
cat processed_data/ABBABABA_concatenated.txt | awk '$10 ~ /[1-9]*\.943$/ { print }'

```
Tip: if you can't interpret a piece of regex, you can paste it into a regex translator tool, for example: [regexr](https://regexr.com/).

There is a lot more that `awk` can do, but we will leave it there!  
With some more advanced tricks, awk can do more than just the simple pattern matching and arithmetic in our examples. Here are some tasks of things that I have used `awk` to do recently:  
* designate a new sample as my reference sample, and repolarize all my genotype calls according to the new reference  
* randomize genotype phasing  
* convert my data's file format from a fasta format to a program's bespoke input format  
* remove all sites that are missing data in at least 2 out of 3 focal samples, regardless of missingness in other samples  
* infer the most parsimonious ancestral states for my DNA sequences
* break up my sequencing dataset into genomic chunks that are at least 500 bp in size and separated from other chunks by at least 1 kb of gaps 
* filter out sites that are non-variable in my ingroup while ignoring variants restricted to my outgroup
* generate a multi-sample fasta sequence file from a VCF genotype file, padding gaps with N's.
* undo genotype imputation  

# Part 5: Day to day on the command line

We have now looked at a lot of command line basics - moving around on the command line, editing files, and constructing a pipeline. Let's look at some housekeeping and day-to-day tasks to make life on the command line a little easier or more efficient.  

## Compressed files  

A special case we run into frequently in bioinformatics is dealing with compressed files. Genomes are big, so bioinformatics frequently involves working with unusually large files. To save space, these files are frequently "compressed". Compression is a way of reducing filesizes through a variety of tricks, such as replacing strings of characters with shorter codes. These codes usually end up looking like a random jumble that is not human-readable, but your computer can read them. Many bioinformatics programs can work directly on both compressed and uncompressed data, while others will demand the data be uncompressed first (or compressed a certain way first). We can toggle between compressed and uncompressed formats using some simple commands.  

(Side-note: tools and formats involving compressed data usually contain the letter "z").  

To look at the contents of a compressed file, we can use `zless` instead of `less`.
```bash
less raw_data/genotypes.vcf.gz
#it will ask you if you are sure you want to look at compressed data. If you say "y", you will see the jumble.
#press q to exit less

zless raw_data/genotypes.vcf.gz
#now it is human readable
#press q to exit less
```

To print the contents of a compressed file, we can use `zcat` instead of `cat`.
```bash
cat raw_data/genotypes.vcf.gz
#a random looking jumble

zcat raw_data/genotypes.vcf.gz
#now it is human readable
```
`zcat` also allows us to uncompress and pass the contents of a compressed file through a pipeline to programs that otherwise can't handle compressed data. Importantly, this saves us the intermediate step of uncompressing a file and writing the contents to our disk just to feed it into a pipeline. Doing that would waste time and leave us with a potentially huge uncompressed data file taking up storage space on our computer. 
```bash
#count number of sites in our VCF file
zcat raw_data/genotypes.vcf.gz | grep -c -v "^#"
```
`grep` similarly has a version that can work on compressed files: `zgrep`.  
```bash
#count number of sites in our VCF file
zgrep -c -v "^#" raw_data/genotypes.vcf.gz 
```

To simply unzip a file to create an uncompressed copy, you can use `gunzip`:  
```bash
gunzip raw_data/genotypes.vcf.gz
#by default, the original compressed .gz version is not kept
```

If you run into the opposite problem - needing to compress a file - you can use `bgzip` to do so, either saving the result as a compressed `.gz` file or piping the compressed data into a pipeline. You can also pipe data directly into `bgzip` at the end of a pipeline to compress it as one last step before printing it to an output file.  
```bash
#compress an existing uncompressed file
bgzip raw_data/genotypes_uncompressed.vcf
#the result is automatically given the extension ".gz"

#combine zcat and bgzip to read a compressed file for other tools, and compress the modified data again before saving it to a new file
zcat raw_data/genotypes.vcf.gz | sed "s/sample1/sampleA/g" | bgzip > genotypes_renamed.vcf.gz
```

Note that there are many different programs for compressing data, each using a slightly different algorithm (and many offering different algorithms to choose between). These different compression formats offer different tradeoffs between how long compression/decompression takes vs amount of space saved, for example. The ones you will likely encounter the most in day-to-day bioinformatics, at the time of writing, will likely be `bgzip`, `gzip`, and `tar`. When you get to the point of wanting to archive large data files into deep storage where they may not be touched for years, you may want to instead reach for a heavier (but slower) compression tool or one designed specifically for your data type (eg fasta, fastq) to maximize your storage space savings. Some examples to consider at the time of writing include `xz`, `SPRING2` or `Genozip`, for example.  

### history

Forgot to write down the parameters you used with an important command? Can't remember the last thing you did yesterday? Bash saves a text file listing all the commands that you have run. The number of commands it will remember is variable, typically 500 by default. To access this list, you can use the command `history`. Usually you won't want to print the whole 500 lines to your terminal, so you will either combine it with `less` or `tail`, for example. Try it out:  
```bash
history | less #press q to exit when done
history | tail #view the last few lines (most recently-run commands)
```
(Make sure not to rely on "history" to store important details! Not all history gets saved when you have multiple Terminals open, and it will eveentually get overwritten).

### screen

If `ssh`ing into a remote server using your command line, you may run into the problem of needing to run a long command that will crash if you lose Internet connection, need to close your laptop, or lose `ssh` connection for any other reason. Luckily, there are workarounds that can allow you to close a session on your computer's terminal without your session ending on the remote server. Any processes you have running there will continue to run without you, and your command line will be right as you left it when you `ssh` back in again. The command that lets you do this is `screen`.  

To use screen, run it like this: `screen -S name_of_screen_session`. Giving each session a unique name allows you to have multiple sessions running and switch between them.  Let's try! (Warning - all other text will be cleared from your Terminal)  
```bash
screen -S test_screen_session
```
Now, run some random test commands to fill your Terminal with some text. For example:  
```bash
echo "this is just some filler"
echo "running some random commands"
echo "will this text still be here if lose our connection and have to restart the session?"
```
To leave ("detach") a `screen` session, type `ctrl-a + d` (hold down ctrl while typing "a", then "d")  
If you are on a remote server, you could now shut down your computer if needed and your remote `screen` session would still be waiting for you when you got back.  
To "reattach" a screen session, run:
```bash
screen -r
```
You should now see all the text that was originally in your terminal in that screen session before you detached.  

If you have multiple screen sessions running, you can list them using the command `screen -ls`. In those cases, the output may look something like this:  
```
There are several suitable screens on:
	97592.test2	(Detached)
	97463.test	(Detached)
Type "screen [-d] -r [pid.]tty.host" to resume one of them.
```
In the above example, there are two screen sessions, named "test" and "test2". Each screen session is given an ID number - in the above example, "test" has ID number 97463 and "test2" has ID number 97592. You can use these ID numbers to select which session you want to reattach, like this:  
```bash
screen -r 97592
```
You will of course need to change the ID number to match that of your own session (found using `screen -ls`).  
If your `screen` sessions get tangled and a session won't reattach because it thinks it is already attached somewhere else (which can happen if your connection got cut off and you login again), you can tell it to detach from wherever it is currently attached and attach to your session using the `-d` flag, like this: `screen -d -r 97592`. 

Once you are done with a `screen` session and want to close it permanently (stopping anything that may be running in that session), run `exit` from within the session.  

`screen` has many more use-cases and features to explore later if it becomes part of your routine, but the features we went over should be able to save you from losing work from broken `ssh` connections. Note that there are other alternatives to screen, such as `tmux`, so you can shop around for the option that works best for you.  

### checking storage space

Bioinformatics files can be huge. Often storage space is a limitation, so it helps to know what we are working with. To find out how much storage space is free on your system, use the `df` ("disk free") command:  
```bash
df
```
This will show you a list of drives on your system, and how much storage space they have in use vs available to use. The rightmost column will tell you the path to the directory being referred to, column 2 tells you how much total space exists on that drive, and column 4 tells you how much of it is unused and available to you. The default formatting can be hard to read, if you use the `-h` ("human-readable") flag it will translate the report into units of Bytes, Kibibytes, Mebibytes, Gibibytes, etc (those are not typos, they are units using a slightly different base than kilobytes, megabytes, etc... they are close enough to ignore the differences unless you are doing something very precise).  
```bash
df -h
```
Here is an example:
```
Filesystem        Size    Used   Avail Capacity iused ifree %iused  Mounted on
/dev/disk3s1s1   926Gi    13Gi    57Gi    19%    459k  600M    0%   /
devfs            203Ki   203Ki     0Bi   100%     702     0  100%   /dev
/dev/disk3s6     926Gi    10Gi    57Gi    15%      10  600M    0%   /System/Volumes/VM
/dev/disk3s2     926Gi    17Gi    57Gi    23%    2.2k  600M    0%   /System/Volumes/Preboot
```
In the above example, the main filesystem has a capacity of 926 Gi (= 994 gigabytes), of which 57 Gi are free and available to use.  

Make sure to check your storage space every now and then if you are working with very large files (eg, whole genome datasets, large sequencing runs). It is quite unpleasant to have a program running for hours or days only to exit with a "disk space full" error message. 

### copying files between servers

Transferring files between your computer and remote servers can be a major headache when starting out. There are plenty of programs to smooth the process (eg, Filezilla) and provide a graphical user interface for the process, but it can be annoying to interrupt your flow by leaving the command line and clicking through a different application. Instead, it would be nice to just copy files between computers/servers the way that you can with the `cp` command within a computer. `scp` fills that niche.  

`scp` stands for "secure copy", and works similar to `cp` - just provide the path to the file you want to copy, and then the path to where you want to copy it to. The difference is that for a file on a different computer/server, you need to provide your username and the address of that server - you should already know this address from using the `ssh` command and when given your login credentials. This may either be in the form of a regular IP address (eg, 123.4.56.78) or a name for the server (eg, exampleserver.test.university.ca). You will also need to know your username (the same username you use to login with ssh). Like `ssh`, your username and the server address get put together separated by an `@` symbol, like this: `username@exampleserver.test.university.ca`. Then, you add the path to the file you want to copy (or the path you want to copy it to) separated by a `:` symbol, like this: `username@exampleserver.test.university.ca:/home/path/to/the/thing/to/copy`.  
`scp` can either copy files from your local computer to a remote server like this: `scp path/to/local_file username@exampleserver.test.university.ca:/home/path/to/where/you/want/it/copied` or copy files from a remote server to your local computer like this: `scp username@exampleserver.test.university.ca:/home/path/to/file/on/remote/server path/to/where/you/want/it/copied `. Just like `cp`, the path to the file you want copied goes first (whether that is on the remote server or local computer), and the path to the place where you want the copy placed goes second (whether that is on the remote server or local computer). 

Note that if you logged into the remote server and want to run `scp` to fetch/place files on your laptop, it is not trivial since most laptops don't have a stable IP address. There are workarounds, but the easiest is to just open a new terminal on your laptop and `scp` from your laptop instead of doing it from your account on the remote server.    

Note: if using UBC's ARC servers, an alternative is to use ARC [OnDemand](https://ondemand.arc.ubc.ca/) for file transfers. Once you log in, you can go to "files" and upload or download files there, if you prefer a graphical user interface.  

# file permissions
When sharing files between users or when writing your own scripts, one concept that you may encounter is **permissions**. Permissions control who can view or edit a file, and whether a file can be executed as code. Those three actions are controlled separately, and are as follows:  
* Read: a user can open and view the contents of a file.
* Write: a user can edit the file.
* Execute: a user can run the file as code.

By default, most files that you create will have read and write permissions for you, but will not have execute permissions. That is a safety measure that stops you from accidentally running a random (or malicious) file as code. If you try to run something that does not have execute permissions, you will get the error message `Permission denied`. That means that before you can run a newly-written script, you need to tell bash that you do in fact intend for the file to be executable. This is done with the `chmod` function. `chmod` can change the owners and permissions of a file that you own. 

If you want to add executable permissions to a file, you use `+x` with `chmod`, for example, `chmod +x script.sh`. After doing that, you should be able to run your code. One thing to be aware of is that sometimes, drives can be set up such that nothing on the drive can be executed no matter the permissions you set. If that is the case, the owner of the server should have informed you of where you can place executable files so that they can run.  

Other permissions are set the same way (`chmod +r` to add read permissions, `chmod +w` to add write permission). Permissions can also be taken away, using `-x`, `-r`, or `-w`.  

The other aspect of permissions is ownership. There are three categories of user from the perspective of a file:  
* owner: the person who owns the file, usually the person who created the file.  
* group: a designated group of users, for example a group of collaborators or a lab team  
* everyone: anyone who is not the owner or in the designated group  

Those three categories can have different permissions: this allows you to do things like make files private, make files readable only to a selected group of collaborators on a shared server, or make it so that a collaborator can read your files without being able to edit them. By default, you have read and write permissions for files you create, but those files have read-only permissions for others (not editable). Those permissions can each be modified separately by `chmod` (and the owner/group can be changed with `chown`). We won't go over those uses here, but if you run into `Permission denied` errors when trying to share files, those are the commands to look at.  

# Aliases
One thing that we can do to make our lives easier on the command line is to assign **aliases** for commands that we run frequently. An alias is a shortcut for longer commands that we don't want to have to type out every time. An alias is similar to saving something as a variable, except that it is used as a shortcut for commands, it is remembered across sessions (which variables can be but aren't by default), and you don't need to use the `$` symbol to invoke them.  
Aliases get stored in a special file called `~/.bash_aliases`. The `.` symbol in front of the filename makes it an invisible file - it doesn't show up when browsing folders in a GUI or when looking at directories using `ls`, but it can be edited just like a normal file, and it appears when using the `-a` flag with `ls` ("a" stands for "all"). This file may not exist if you have never made an alias before, but will be read by bash next time you open a new terminal session after creating the file.  
Aliases can be anything that you would like a shortcut for, here are some examples of ones that I use:  

`alias rm="rm -i"`: this makes it so that every time I run the `rm` command to remove a file, it adds the `-i` ("interactive") option without me needing to remember to type it. This makes `rm` ask me if I am sure before deleting anything, to save me from accidents. When I want to delete hundreds of files at once without being bothered, I can add the `-f` flag to override the `-i` command and force deletion without it asking me about every single file.  
`alias hub="cd ~/Documents/GitHub"`: this is an alias for me to `cd` into my Github folder without me needing to type the whole word or remember where it is.  
`alias ll="ls -l"`: this is a fairly popular alias, used to save you from typing all 5 digits of `ls -l`, a command that is usually used *a lot*.  
`alias nseq="grep -c '^>'"`: this is a handy command to count the number of entries in a fasta file, something I need to do a lot.  
`alias nvcf="grep -c -v '^#'"`: this one lets me count the number of sites in a VCF file.  
`alias nia="ssh username@IP_address"`: this allowed me to `ssh` into a server without having to type the whole IP address.  

All those aliases have the form `alias name_of_alias="command that you want to make an alias for"`.

Try writing or picking a bash alias that would be useful to you. You can add this to your account's `~/.bash_aliases` file any way that you like to edit a text file, for example, using `cat` or `nano`. Once you have added an alias, it won't take effect right away, because bash won't have read your alias file. You will need to close your session and open a new session, at which point bash will read your alias file.    
To edit the file with `cat`, run `cat >> ~/.bash_aliases`, then type or paste what you would like added, hit "enter" to add a line break, then type `ctrl+d` when you are done.  
To edit the file with `nano`, run `nano ~/.bash_aliases`, paste or type the alias you want to add, then exit nano with ctrl+x. It will ask you if you want to save you changes; type `y` if you do.  

Note: not all systems are set up this way. If your `~/.bash_aliases` is not working, you will likely have to modify another file, `~/.bashrc`, to have a code block that says:
```
if [ -f ~/.bash_aliases ]; then
    . ~/.bash_aliases
fi
```

# Installing programs

To use a new program, the first step is of course to download it. This can be done many different ways depending on the source of the file, and can be a bit intimidating when new to the command line. 

### Downloading a file from the Internet  

(Side note: always be extra wary about downloading things on servers! Being hit with a ransomware attack is never fun, but it is extra not-fun when involving potentially hundreds of thousands of dollars worth of scientific data).  

Many programs are distributed as files on the Internet, whether that be releases hosted on Github, a scientist's personal website, or elsewhere. To get those files, you could go the graphical point-and-click route of clicking the link in a browser, downloading it, and moving the file where you want. However, that often is not an option when working on servers which may not have an Internet browser at all. Instead, we can download the file using the URL with the command `wget`. `wget` is run like this: `wget URL_of_thing_to_download`.  

For example, this command would download a photo I took of a Vested Blackberry flower:  
```bash
wget https://inaturalist-open-data.s3.amazonaws.com/photos/700497446/original.jpg
```  

![Image of a Vested Blackberry's pink flower](https://inaturalist-open-data.s3.amazonaws.com/photos/700497446/original.jpg)

To use `wget`, you need to know the address of the thing you want to download. To find this from an Internet browser, you can right-click on a link and choose "copy link address" (or equivalent). (The address should start with `http`, `https`, or `ftp`) Then, just paste that address into your `wget` command. `wget` will download the file into your current working directory.    
<img width="590" height="366" alt="image" src="https://github.com/user-attachments/assets/6d80db48-88bd-4b16-ac5a-04163d8cd7fc" />

Upon downloading, many programs come as something called a "tar ball". This is a compressed folder with a `.tar` or `tar.gz` extension, and it allows you to more efficiently download whole directories full of potentially large files. Once downloaded, to open the tar file up so that you can use its contents, you use the `tar` command. Typically, you will need to run it like this:  
`tar -zxvf directory_name.tar`  
* `-z`: use `gzip` with the compression (used for `.tar.gz` files)  
* `-x`: extract (uncompress the tarball)  
* `-v`: (optional) verbose - list out the files as they get extracted  
* `-f`: the name of the tar file to extract  

Afterwards, your `tar` file should have turned into a normal directory full of files.  

Note: sometimes a piece of software will come as a `.zip` file instead of a `.tar.gz` file. Those can be uncompressed using the command `unzip` instead of `tar`, like this: `unzip example_directory.zip`. Still others may come as `.gz` (not tar) files - those can be unzipped with `gunzip` like this: `gunzip  example_directory.gz`.  

Sometimes, your downloaded tool will come ready-to-run with no further efforts required. Other times, you will have to do additional steps to install the software before you can run it. These steps vary, so a deep overview is beyond the scope of this workshop - usually, a program will come with instructions on their website explaining exactly what needs to be done for installation to succeed. These instructions will often involve using the command `make`, which reads something called a `makefile` to prepare the code to be ready to run on your machine in a process called compiling.   

Another common installation workflow is to clone repositories on Github, which is a popular host for bioinformatics tools. Cloning repositories is done through the `git clone` command - you just need the URL for the github repository, and then you can download the whole thing like this: `git clone https://github.com/username/name_of_repository`. The whole repository will then be downloaded into your working directory. Like other workflows, in some cases the program will come ready-to-run and in others cases you will need to do additional steps.

Installing programs can be quite the headache, and many programs come with long lists of prerequisites - dependencies (other programs or packages that are required before the focal program can run). Balancing all these dependencies (which may conflict between programs) can become a challenge. Luckily, there are several solutions that can allow you to safely install multiple dependencies at once, and to have conflicting versions available to use with different programs without interfering with each other. This is the concept of **environments** or **containers**. [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) is a very popular example which most bioinformaticians will eventually run into - it can make very complicated installations as easy as three commands (make a new environment, enter that environment, and install the requisite packages). Alternatives you may run into include [mamba](https://mamba.readthedocs.io/en/latest/user_guide/mamba.html), Docker containers, and [Singularity](https://docs.sylabs.io/guides/latest/user-guide/) containers.   

# PATH variable
Bash includes some special variables that are set automatically - environmental variables. Most of them handle background things that you won't need to alter, but one environmental variable that you may occasionally need to interact with is `$PATH`. `$PATH` is a list of paths which tells bash where it should look for executables (code) when running commands. For example, when running `ls`, bash scrolls through the directories listed by $PATH until it finds the code for the `ls` program. Basic commands (like `ls`, `grep`, etc) have their code in standard locations that are already included in `$PATH`. To run other commands (e.g., programs you download or scripts you write), you will either need to place them into a directory that is in PATH, or specify the whole path to the executable when you run it, or add its directory to PATH so that bash can find it.

You can find out what directories are included in your `$PATH` by running `echo $PATH`. This will spit out the contents of that variable, giving you a list of paths separated by `:` colons. These are the paths where bash searches for programs to run.  
If you want to be able to run a program in a different directory without specifying the full path when you run it, or if a program you are running needs to be able to run dependencies, you can add a new path to your PATH variable by redefining that PATH variable with your new path separated by the rest of the paths by a ":" symbol.  
For example, let's imagine we want to add `/home/scripts` to our $PATH. We can do that like this:  
`PATH=$PATH:/home/scripts`  
This has the effect of appending `:/home/scripts` to the existing PATH variable. Bash will now search through `/home/scripts` after searching through the other paths that were already in PATH. This modification will last until the end of your session - when you close your terminal and start a new session, $PATH will be reset to its original value.  
(there is some subtlety around when you need to include double quotes and when you need to include the command `export`, but you probably won't need to know that unless you are doing more advanced things beyond the scope of this tutorial. It is also possible to make $PATH automatically set itself the way you want so you don't have to do so every time you start a new session - for that you will need to modify your `~/.bash_profile` file, beyond the scope of this tutorial).  

When you start accumulating multiple versions of the same program (e.g, updating while keeping old versions for reproducibility of old pipelines, or sharing between users), things can get confusing. If you have multiple versions of the same program visible to bash in your $PATH, bash will use the first one that it finds when going through the list of paths in $PATH. You can check which copy bash is using by using the `which` command, which tells you the full path to a particular program (if bash can find it in $PATH).  
For example, try running `which ls` and `which python` (or how about `which which`!).  

If you want bash to search a new path *before* searching other paths, so that it will use programs in that directory instead of other possible copies, you can instead prepend your new path to the front of the $PATH variable, like this:  
`PATH=/home/scripts:$PATH` (note we have the `:` symbol separating our paths)  
That will now be the first thing that bash searches, the the versions in that directory will take priority over other versions that may be in other directories.  

Note that in practice, you don't necessarily often need to modify $PATH - instead, you can just give bash the full path to the program you are running, so that there will be no confusion in the future over which version was actually run when you look at your code. However, even with that habit you may encounter situations where you need to modify $PATH because a program needs to be able to locate other dependencies when running.  

# Putting it together: making bash scripts

By now, we have covered most of the tricks that you will need to do biology on the command line. So far, we have been writing/pasting our commands directly into the command line. If working on a local server, you can do everything this way, copy-pasting whole chunks of text into your Terminal as needed. Sometimes though, you may need to save a series of commands as a script that you can run, either to avoid copy-pasting or to allow you to use HPC clusters. 

A bash script is a just text file that contains bash code. When you run it, bash will execute the code line by line until it reaches the end. All the bash tricks that we previously went over can be used (loops, variables, etc). For this to work, all your text file needs is something called a **shebang**. This is a line that needs to be at the very top of the text file and tells bash what language the script is, so that it knows how to read it. The shebang starts with `#!` and then gives a path. For bash scripts, there are generally two alternatives that you may encounter: `#!/usr/bin/env bash` (usually always works) or `#!/bin/bash` (works on most systems but not all). After the shebang line, you can put as many lines of code as you want.

Let's make a bash script to run. We will use `cat >` here to be able to enter it directly on the command line.
```bash
cat > example_bash_script.sh
#after entering that command, it will wait for you to enter text. Copy-paste the script contents in the next text box, hit "enter" to make a final line break, then press ctrl-d to finish
```
```bash
#!/usr/bin/env bash

echo "this is an example bash script"
echo "it can have as many lines as you would like"
```
We could try to run it now:
```bash
#provide the path to the script, which is probably in your current working directory if you just ran the previous cat command
./example_bash_script.sh
```
You should get the error message "-bash: ./example_bash_script.sh: Permission denied". Before we can run our new script, we have to tell bash that it is safe by adding "executable" permissions to the file. 
```bash
#tell bash the file is executable
chmod +x ./example_bash_script.sh

#now run the script
./example_bash_script.sh
```

That example script was pretty boring, let's use some more tricks in it:
```bash
#!/usr/bin/env bash

#you can define bash variables in a script (they are only used in the script, they will be forgotten when the script is done)
GENE=MC1R

#you can use those bash variables in subsequent lines
echo "this script is analyzing the gene $GENE"

#you can use loops
for sample in sample1 sample2 sample3 ; do echo "now analyzing $GENE in $sample" ; done
```

One handy aspect of bash scripts is that you can pass variables from the command line to a script, allowing you to re-use bash scripts in different contexts. This is done by listing those variables separated by spaces in your command when you run the script, and referring to those values in your script by their position ($1, $2, etc). Let's try:  

```bash
cat > example_bashscript2.sh
```
```bash
#!/usr/bin/env bash

#this script gets the variables of interest from the command line. To make the script more readable, it can be handy to save them with an understandable name
GENE=$1
SAMPLE=$2
REFERENCE=$3

#the rest of the script can use those values
echo "mapping $SAMPLE to $REFERENCE"
echo "extracting $GENE from $SAMPLE"
echo "done analyzing $GENE from $SAMPLE, using $REFERENCE as reference."
```
```bash
chmod +x example_bashscript2.sh
./example_bashscript2.sh MC1R sample_1 Ceratopipra_rubrocapilla
```

Which do you prefer: copy-pasting code directly onto the command line, or running it as a bash script?

# moving from your local server to a HPC: interacting with slurm

After learning bash coding, there is another learning curve: high performance computing. If you have access to a server with enough computing power to meet your needs, you may never need to use an HPC. However, if you are working with tasks that require a lot of computational resources or if you don't have access to a Linux server (or you just want your commands to finish faster), you might need to work on a High Performance Computing cluster like UBC ARC Sockeye or one of the [Digital Research Alliance of Canada](https://www.alliancecan.ca/en/services/compute) clusters. These systems usually have massively more computing power than a single server. They are made up of multiple nodes (computers) connected together and can be shared among many users. To make sure the system doesn't get overloaded and that computing power is shared fairly, you don't run heavy commands directly from the command line on an HPC. Instead, you will submit a batch script to a scheduling manager, and the scheduling manager will take care of deciding whose turn it is and running the scripts as soon as space opens up. 

When you `ssh` into an HPC, you will be in the "login node" which you share with other users and where you can prepare your input files and scripts. When you submit your script to the scheduler, it will run them on a different computer: one of the compute nodes. Those compute nodes are the workhorses that often have a lot of CPU power (cores) and/or memory (RAM). (Different HPCs offer different resources of CPUs, GPUs, and RAM). You generally won't have direct access to those compute nodes. Instead, you can get updates while it is running, and then once the task is done the results will be visible to you from the login node.

A common scheduling manager you may encounter is called SLURM. The scripts that you give SLURM are called "jobs". These are for the most part just normal bash scripts, but with a few extra lines at the start to tell SLURM how you want the job to be run. This usually entails which computational resources you want, and how long you want them for. Those options go after the shebang line, and start with `#SBATCH`. There are a loto f options to explore, but a few you will likely want to use include:
`#SBATCH --time=`: tell slurm how long you want your script to be able to run. If it doesn't finish before the time limit, the job will be ended. If you ask for too little time, your job will not finish. However, asking for less time means that slurm may be able to schedule you in sooner. 
`#SBATCH --output=`: tell slurm the name of a file where you want it to save any stdout messages
`#SBATCH --job-name`: a unique name for your job so that you can recognize it in the schedule
`#SBATCH --mem=`: request a certain amount of memory
`#SBATCH --nodes=`: how many nodes would you like to ask for

Here is an example HPC script:

```bash
#!/bin/bash
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=0
#SBATCH --time=00:40:00
#SBATCH --job-name example_job
#SBATCH --output=output_file.txt

echo "this is just an example"
```

When our script is ready, we give it to slurm with the command `sbatch`, like this: `sbatch example_script.sh`. It might run right away, or it might have to sit in the queue for a while until a node is available. To see whether it is running, you can use the command `squeue` to view slurm's queue. You probably don't want to see everyone's jobs, so you can narrow it down to just yours using the `--user` flag with your username, like this: `squeue --user elsemikkelsen`. This will show you a list of the jobs you have submitted. You will be able to see their status, and how much time they have left.

If you need to cancel a submitted job, you can do so using `scancel`. You will need to tell it the job ID, which you can find out by looking at the first column of the `squeue` output. For each job you want to cancel, run `scancel --job JOBID` (replace JOBID with the number of the job ID you found from squeue).

Installing and running programs on an HPC is another learning curve. Many popular tools will already be installed, but they are isolated as modules. To run a program, you need to load their module (and any prerequisite modules). This allows the HPC to harbour multiple conflicting pieces of software. This is done with the command `module load name_of_module`, for example `module load blast+/2.7.1`. Those module load commands will need to be included in your bash script if you want to use something installed in a module. To search modules and find out their prerequisites, you can use the command `module spider`. For example, to search for blast modules, you could run `module spider blast`. 

This has just been a very brief overview to get you started, but if you use an HPC system there are many more tricks and pitfalls you may encounter. If using one of the Digital Research Alliance of Canada clusters, there is a [wiki](https://docs.alliancecan.ca/wiki/Technical_documentation) full of documentation to explore.


# Practice Problems
1) count how many different populations there are in column P1.
2) count how many samples of *C. rubrocapilla* there are.
3) change all instances of "InambariW" to "Inambari_West"
4) remove sample Ceratopipra_erythrocephala_CN626 from the dataset
5) select the 20 entries with the lowest value of BBAA
6) select the 20 entries with the highest value of ABBA
7) make a new file containing all entries with sample Ceratopipra_chloromeros_S3, but don't include the ABBA, BABA, or BBAA columns, and make sure it is sorted by Z score from highest to lowest. (You can do the pipeline in 2 parts).

1) `cut -f 1 | tail -n +2 | sort | uniq | wc -l`  
2) `cut -f 2 | grep "rubrocapilla" | sort | uniq | wc -l`  
3) `sed "s/InambariW/Inambari_West/g"`  
4) `grep -v "Ceratopipra_erythrocephala_CN626"`  
5) `tail -n +2 | sort -n -k 8 -r | head -n 20` OR `tail -n +2 | sort -n -k 8 | tail -n 20`  
6) `tail -n +2 | sort -n -k 9 | head -n 20`  
7) `head -n 1 > new_data.txt ; grep "Ceratopipra_chloromeros_S3" | cut -f 1-7 | sort -n -k 5 -r >> new_data.txt' 


## Harder problems:  
(There are fancier ways to do these things much more succinctly, but can you do it using only command/regex/flags from this tutorial?)  
1) split column 2 so that instead of giving the full sample name (eg. Ceratopipra_chloromeros_B106768), it has the species name in one column and the sample number in a different column (eg, Ceratopipra_chloromeros  B106768).  
2) select all the columns where rubrocapilla is in column P1 and mentalis is in column P3  
3) oops, name mixup. Change all instances of rubrocapilla to erythrocephala and all erythrocephala to rubrocapilla.  
4) Add a new column to the file. This new column should contain the name of the species for the sample in column 2, but don't alter the contents of column 2. Place this new column in between column "P3" and column "D". You can use up to 3 lines of code for this.  

Here are my solutions:  
1) `sed "s/SampleID/SpeciesName\tSampleNumber/g; s/Ceratopipra_/Ceratopipra@/g; s/_/\t/g; s/Ceratopipra@/Ceratopipra_/g" processed_data/ABBABABA_concatenated.txt`. 
2) `grep -P "^rubrocapilla\t.*\tmentalis" processed_data/ABBABABA_concatenated.txt`
3) `sed "s/rubrocapilla/PLACEHOLDER/g; s/erythrocephala/rubrocapilla/g; s/PLACEHOLDER/erythrocephala/g" processed_data/ABBABABA_concatenated.txt`. 
4)
```
cut -f 2 processed_data/ABBABABA_concatenated.txt | sed "s/Ceratopipra_/Ceratopipra@/g; s/_.*$//g; s/@/_/g; s/SampleID/Species_name/g" > temp_SpeciesNames
cut -f 1-3 processed_data/ABBABABA_concatenated.txt | paste - temp_SpeciesNames > temp_FourColumns
cut -f 4- processed_data/ABBABABA_concatenated.txt | paste temp_FourColumns - >
```  
Note - some of those are a bit clunky and could be done much more elegantly using other tools, a different language, or more advanced syntax - this was just meant to illustrate that you can do quite a bit with only some very basic commands/syntax.  

Bed files store genomic location/interval information: column 1 is chromosome name, column 2 is start position, and column 3 is end position. Many tools will not work as expected if the file is not sorted properly: chromosomes are expected to be sorted by name "lexicographically" (ie, alphabetically instead of numerically). The file `examples.bed` is not properly sorted. Build a `sort` command to sort it firstly by chromosome name (column 1) lexicographically, and then by start position numerically (column 2).  
```bash
sort -f -k1,1 -k2,2n examples.bed > examples_sorted.bed
```
