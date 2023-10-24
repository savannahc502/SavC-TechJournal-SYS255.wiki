Further Reading for Myself: 
* https://www.freecodecamp.org/news/bash-scripting-tutorial-linux-shell-script-and-command-line-for-beginners/
  - "A `bash script is a file containing a sequence of commands` that are executed by the bash program line by line. It allows you to perform a series of actions, such as navigating to a specific directory, creating a folder, and launching a process using the command line. By saving these commands in a script, you can repeat the same sequence of steps multiple times and execute them by running the script." 

What is Bash?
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