# What is Bash?
* Bourne Again Shell 
* Analogous to the Windows CMD. It is a Command Line Interpreter (CLI) that is meant to implement the POSIX standard. 
* Written in 1989, to replace Bourne Shell created in 1976
* **_Default_** shell for most "nix operating systems, though there are others like: ksh, zsh, csh, etc." 

Why is It Important? 
* The native interface into multiple types of server operating systems and network/security appliances. 
* If proficient, CLI is markedly more efficient and repeatable (through scripting) than mouse and keyboard GUI interaction. 
* Even windows Server as you have seen on FS01 has adopted the "less-is-better" philosophy. 

Convergence
* Bash on Windows => PowerShell on Linux
  -  `pwsh` command
  - https://adamtheautomator.com/powershell-linux/

The Lab
* A brief primer about interactive bash, as well as bash scripting
  - Text manipulation
  - Looping constructs
  - Scripting
  - Variables
* Reading
  - A bit more on the shell
  - A PowerShell primer that will be useful next week 
    - What does the presenter say at minute 4 that might cause contention among your cybersecurity faculty? 

Lab Overview Notes: 
* `Write-Host`: good for formatting, like an "enter" 
* The Path Environment Variable is super important! -- `echo $PATH`

# Further Bash Reading for Myself: 
* https://www.freecodecamp.org/news/bash-scripting-tutorial-linux-shell-script-and-command-line-for-beginners/
  - _**Most of the info below is copied from here**_

What is Bash? 
  - "A `bash script is a file containing a sequence of commands` that are executed by the bash program line by line. It allows you to perform a series of actions, such as navigating to a specific directory, creating a folder, and launching a process using the command line. By saving these commands in a script, you can repeat the same sequence of steps multiple times and execute them by running the script." 
* Difference Between Bash and Shell? 
  - The terms `"shell" and "bash" are used interchangeably`. But there is a subtle difference between the two.
  - The term "shell" refers to `a program that provides a command-line interface` for interacting with an operating system. 
  - Bash (Bourne-Again Shell) is one of the most commonly used Unix/Linux shells and is the `default shell` in many Linux distributions.
* Commands Tend to Follow this Format: 
```
command [OPTIONS] arguments
```
* Naming Convection: bash files end in `.sh`
* Shebang
  - Bash scripts start with a `shebang`. Shebang is a combination of bash # and bang ! followed by the bash shell path. This is the first line of the script. Shebang tells the shell to execute it via bash shell. Shebang is simply an absolute path to the bash interpreter.
  - Example Command: 
```
#!/bin/bash
```

***

Example of Creating a Bash File:
* Create a file named run_all.sh using the `vi command`. You can use any editor of your choice.
  - https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-4:-DHCP#helpful-vi-commands-from-hsanokklis
  - https://www.computerhope.com/unix/uvi.htm#Making-Simple-Changes
```
  1 #!/bin/bash
  2 echo "Today is " `date`
  3
  4 echo -e "\nenter the path to directory"
  5 read the_path
  6
  7 echo -e "\n you path has the following files and folders: "
  8 ls $the_path
```
* Line #1: The shebang (#!/bin/bash) points toward the bash shell path.
* Line #2: The echo command is displaying the current date and time on the terminal. Note that the date is in backticks.
* Line #4: We want the user to enter a valid path.
* Line #5: The read command reads the input and stores it in the variable the_path.
* Line #8: The ls command takes the variable with the stored path and displays the current files and folders.

***

Making the Bash Executable
* To make the script executable, assign execution rights to your user using this command:
```
chmod u+x run_all.sh
```
* chmod modifies the ownership of a file for the current user :u.
* +x adds the execution rights to the current user. This means that the user who is the owner can now run the script.
* run_all.sh is the file we wish to run.
* You can run the script using any of the mentioned methods:
  * sh run_all.sh
  * bash run_all.sh
  * ./run_all.sh

## Basic Bash commands (echo, read, etc.)
Here is a list of some of the most commonly used bash commands:
* cd: Change the directory to a different location.
* ls: List the contents of the current directory.
* mkdir: Create a new directory.
* touch: Create a new file.
* rm: Remove a file or directory.
* cp: Copy a file or directory.
* mv: Move or rename a file or directory.
* echo: Print text to the terminal.
* cat: Concatenate and print the contents of a file.
* grep: Search for a pattern in a file.
* chmod: Change the permissions of a file or directory.
* sudo: Run a command with administrative privileges.
* df: Display the amount of disk space available.
* history: Show a list of previously executed commands.
* ps: Display information about running processes.

## Bash Input
1. Reading the user input and storing it in a variable
   - We can read the user input using the `read command`:
```
#!/bin/bash
echo "Today is " `date`

echo -e "\nenter the path to directory"
read the_path

echo -e "\nyour path has the following files and folders: "
ls $the_path
```

2. Reading from a file
   - This code reads each line from a file named input.txt and prints it to the terminal.
```
while read line
do
  echo $line
done < input.txt
```

3. Command line arguments
   - In a bash script or function, $1 denotes the initial argument passed, $2 denotes the second argument passed, and so forth.
   - This script takes a name as a command-line argument and prints a personalized greeting: 
```
#!/bin/bash
echo "Hello, $1!"
```

## Conditional Statements and Loops in Bash
* Expressions that produce a boolean result, either true or false, are called conditions. There are several ways to evaluate conditions, including if, if-else, if-elif-else, and nested conditionals.
* ALWAYS REMEMBER THE DO AND DONES FOR LOOPS

* Formatting Syntax: 
```
if [[ condition ]];
then
	statement
elif [[ condition ]]; then
	statement 
else
	do this by default
fi
```

***

Example of if/else Script to determine if a number is positive, negative, or zero:
```
#!/bin/bash

echo "Please enter a number: "
read num

if [ $num -gt 0 ]; then
  echo "$num is positive"
elif [ $num -lt 0 ]; then
  echo "$num is negative"
else
  echo "$num is zero"
fi
```

***

While Loop that iterates 10 Times Example:
```
#!/bin/bash
i=1
while [[ $i -le 10 ]] ; do
   echo "$i"
  (( i += 1 ))
done
```

For Loop that Iterates 5 Times Example:
```
#!/bin/bash

for i in {1..5}
do
    echo $i
done
```