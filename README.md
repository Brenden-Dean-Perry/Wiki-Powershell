# Powershell
A basic repo to document common powershell commands and usage. 

Intended to be quick and short reference wiki.

This is not intended to be a complete reference, but rather a quick reference for common commands and usage.

## Windows Run Shortcut
To open PowerShell, press
Ctrl + R, then type `powershell` and hit enter.

To run as administrator, from Ctrl + R, type `powershell`, then press Ctrl + Shift + Enter.

# Common Commands
## Basic Commands
### echo - Display a message or output text
This command displays a message or outputs text to the console.
```powershell
echo "Hello, World!"
```

### Clear - Clears the window content
This command clears all history for the interactive window.
```powershell
clear
```

### Get-Date - Display the current date and time
This command displays the current date and time in the console.
```powershell
Get-Date
```

### App Version - Display the version of PowerShell
This command displays the version of PowerShell that is currently running.
```powershell
$PSVersionTable.PSVersion
```

### Version of Application - Display the version of a specific application
This command displays the version of a specific application:
```powershell
ApplicationName --version
```

Or
```powershell
ApplicationName -v
```

Or
```powershell
ApplicationName.exe -version
```

### Comments
This command is used to add comments in the script. Comments are ignored by the interpreter and are used to provide explanations or notes for the code.
``` powershell
# This is a comment
```

Multi-line comments can be created using the `<#` and `#>` syntax:
``` powershell
<#
 This is a multi-line comment
 that can span multiple lines
#>
```

#### git diff - Compare files or directories
Note: This command is not a native PowerShell command, but it can be used in PowerShell if Git is installed and available in the system's PATH.
```powershell
git diff --no-index file1.txt file2.txt
```

This command compares the contents of two files or directories and displays the differences between them. The `--no-index` option allows you to compare files that are not part of a Git repository.

### Aliases
#### Temporary Aliases - Create temporary aliases for commands
You can create aliases for commands to make them easier to remember or type. For example, you can create an alias for the `Get-Process` cmdlet:
```powershell
New-Alias -Name <shortcut> -Value <command>
```

Note: There are two ways to create an alias in PowerShell. You can use the `New-Alias` cmdlet or the `Set-Alias` cmdlet.
New-Alias creates a new alias, while Set-Alias modifies an existing alias. If the alias already exists, you can use the `-Force` parameter to overwrite it.
 
```powershell
New-Alias -Name np -Value Notepad.exe
```

#### Permanent Aliases - Create permanent aliases for commands
You can create permanent aliases for commands by adding them to your PowerShell profile script. The profile script is a PowerShell script that runs every time you start a new PowerShell session.
Steps:
1. Create the profile file (if it doesn't exist yet):
```powershell
if (!(Test-Path $PROFILE)) { New-Item -Type File -Path $PROFILE -Force }
```

2. Open the profile in Notepad:
```powershell
notepad $PROFILE
```
In the Notepad window that opens, you can add your Set-Alias commands to create permanent aliases. For example:
```powershell
# Permanent Aliases (for single commands) in $PROFILE
Set-Alias -Name np -Value Notepad.exe
```

3. Add your Set-Alias commands to the file, save it, and reload your profile:
```powershell
. $PROFILE
```

#### Aliases with parameters - Create functions with parameters and create aliases for them
You can create functions with parameters and then create aliases for those functions. 

This allows you to create more complex commands that can accept input and perform specific actions.

For example, you can create a function that takes a file path as a parameter and opens it in Notepad:
```powershell
function Open-FileInNotepad {
	param (
		[string]$filePath
	)
	Start-Process Notepad.exe $filePath
}
```
Then, you can create an alias for this function:
```powershell
Set-Alias -Name ofn -Value Open-FileInNotepad
```

Note: functions are temporarily available only for the current session. To make them permanent, you can add them to your PowerShell profile script. For example:
Your $PROFILE file would look just like a regular PowerShell script:
``` powershell
# --- Permanent Aliases (for single commands) ---
Set-Alias -Name gpp -Value Get-Process
Set-Alias -Name np -Value Notepad.exe

# --- Permanent Functions (for commands with arguments) ---
function gs { git status }
function gp { git pull }

# You can also accept extra arguments using $args
function gco { git checkout $args }
```

## Environment

### Set Environment Variable - Set an environment variable
This command sets an environment variable with a specified name and value, allowing you to store configuration settings or other information for use by applications and scripts.

Set temporary environment variable (only for the current session):
```powershell
$env:<variable_name> = "<value>"
```

Set persistent environment variable (available in all future sessions):

Warning: Do not store sensitive information in environment variables, as they can be accessed by other users or processes on the system.
Should be used only when necessary and with caution.
```powershell
setx <variable_name> <value>
```

For example, this command sets an environment variable named "MY_VARIABLE" with the value "Hello, World!":
```powershell
setx MY_VARIABLE "Hello, World!"
```

## Navigation & Searching
### pwd - Print working directory path
This command displays the current working directory path.
```powershell
pwd 
```
Output:
```
C:\Users\<username>\...
```

### cd - Change directory
This command is used to change the current working directory to the specified path or directory name.

Change to the specified directory:
```powershell
cd <directory_path>
```
Or:

```powershell
cd <directory_name>
$ Example: cd Desktop
```

Return to the current directory. Does not change the current working directory:
``` powershell
cd . 
```

Return to the previous directory
``` powershell
cd ..
```

### ls - List directory contents
This command lists the contents of a directory, including files and subdirectories. You can specify a path or directory name to list its contents.
``` powershell
ls <directory_path>

$ Or

ls <directory_name>
```

### dir - List directory contents (alias for ls)
This command is an alias for the `ls` command and can be used to list the contents of a directory.
``` powershell
dir <directory_path>

$ Or

dir <directory_name>
```

### Where.exe - Display the path of an executable
This command displays the path of an executable file, allowing you to locate the file on the system.
```powershell
where.exe <executable_name>
```


### tree - Display directory structure
This command displays the directory structure in a tree-like format, showing the hierarchy of files and directories.
```powershell
tree <directory_path>
```

### ii- Invoke-Item - Open a file or directory
This command opens the specified file or directory using the default application associated with its file type.
```powershell
ii <file_or_directory_path>
```

Open the current directory using the default file explorer
``` powershell
ii .
```

### Search for files or directories
This command searches for files or directories that match the specified pattern, allowing you to locate specific items on the system.
```powershell
Get-ChildItem -Path <directory_path> -Filter <pattern> -Recurse
```

### Search string in files
This command searches for a specified string in files within a directory, allowing you to locate specific content in files.
```powershell
Select-String -Path <directory_path>\* -Pattern <string> -Recurse
```

For example, this command searches for the string "example" in all files within the current directory and its subdirectories:
```powershell
Select-String -Path .\* -Pattern "example" -Recurse
```

Note: This command is similar to the `grep` command in Unix-like systems and can be used to search for text patterns in files. 
However, powershell is slower due to its object-oriented nature, so for large files or directories, it may take longer to complete the search.
Grep is faster for searching text in files, but it does not provide the same level of integration with the PowerShell environment.

You can also install the `grep` command on Windows using tools like Git Bash or Cygwin, which provide a Unix-like environment on Windows.
You can then use the `grep` command in PowerShell by calling it with its full path or by adding its directory to the system's PATH environment variable.

For example, if you have Git Bash installed, you can use the `grep` command in PowerShell like this:
```powershell
& "$Env:ProgramFiles\Git\bin\bash.exe" -l -c "grep -r 'example' ."
```

Or you can create a function in your PowerShell profile to make it easier to use:

Create a Shortcut in $PROFILE:
1. add a function or alias to your PowerShell $PROFILE so you can simply type gbash:
```powershell
function gbash {
    & "$Env:ProgramFiles\Git\bin\bash.exe" -l -i @args
}
```
Then you can use the `grep` command in PowerShell like this:
```powershell
gbash grep -r 'example' .
```

Note: You could also try to add grep.exe to your system's PATH environment variable, but this is not recommended as other .exe files in the Git Bash bin directory may not work properly in PowerShell due to differences in the environment and dependencies.
To do this properly, you would need to place grep.exe in a different directory and add that directory to your system's PATH environment variable, but then you need to ensure that git bash also has access to that directory and can find grep.exe, which may require additional configuration and testing.
That said, it is generally easier and more reliable to use the full path to grep.exe or create a function or alias in your PowerShell profile as described above.

### Replace string in files

| Task | sed Command | PowerShell Equivalent |
|---|---|---|
| Print modified output to stdout | `sed 's/old/new/g' file.txt` | `(Get-Content file.txt) -replace 'old', 'new'` |
| In-place edit (`-i`) in the file | `sed -i 's/old/new/g' file.txt` | `(Get-Content file.txt) -replace 'old', 'new' \| Set-Content file.txt` |
| Case-sensitive replace to stdout | `sed 's/Old/New/g' file.txt` | `(Get-Content file.txt) -creplace 'Old', 'New'` |
| Literal string replace (no regex) in the file | `sed 's/a.b/c.d/g' file.txt` | `(Get-Content file.txt).Replace('a.b', 'c.d') \| Set-Content file.txt` |
| Delete matching lines (`d`) in the file | `sed '/pattern/d' file.txt` | `(Get-Content file.txt) -notmatch 'pattern' \| Set-Content file.txt` |
| Print matching lines (`-n /p`) to stdout | `sed -n '/pattern/p' file.txt` | `(Get-Content file.txt) -match 'pattern'` |

Note: PowerShell uses regular expressions for pattern matching, similar to `sed`. The `-replace` operator is used for string replacement, and the `Set-Content` cmdlet is used to write the modified content back to the file.

Also: '|' is the pipe operator in PowerShell, which passes the output of one command as input to another command. (This is similar concept to piping / chaining / builder patterns in programming languages.)

For example, a builder pattern in C# might look like this:
```Csharp
var result = new StringBuilder()
	.Append("Hello")
	.Append(" ")
	.Append("World")
	.ToString();
```
Where we are chaining method calls to build a string. In PowerShell, we can achieve similar functionality using the pipe operator to chain commands together.

## File and Directory Management
### mkdir - Make a new directory
This creates a new directory (folder) with the specified name.
```powershell
mkdir <directory_name>
``` 

### cp - Copy files or directories
This command copies the specified files or directories to a new location.
```powershell
cp <source> <destination>
```

### mv - Move or rename files or directories
This command moves or renames the specified files or directories.
```powershell
mv <source> <destination>
```

### rm - Remove files or directories
This command removes the specified files or directories.
```powershell
rm <file_or_directory_name>
```

### Get-Content - Display file content (alias gc)
This command displays the content of a specified file, allowing you to view its contents in the console.
```powershell
Get-Content -Path <file_path>
```

Example, this command displays the content of a file named "example.txt":
```powershell
Get-Content -Path "example.txt"
```

Using the alias `gc` for Get-Content:
```powershell
gc -Path "example.txt"
```

Using tail or head to display the last or first lines of a file:
```powershell
gc -Path "example.txt" -Tail 10
```
Or:
```powershell
gc -Path "example.txt" -Head 10
```

### New-Item - Create a new file or directory (alias ni)
This command creates a new file or directory with the specified name and type.
```powershell
New-Item -Path <path> -Name <name> -ItemType <type>
```
Example, this command creates a new text file named "example.txt" in the current directory:
```powershell
New-Item -Path . -Name "example.txt" -ItemType "File"
```

Shortcut to create a new file using ni (alias for New-Item):
```powershell
ni -Path . -Name "example.txt" -ItemType "File"
```

With inital value:
```powershell
ni -Path . -Name "example.txt" -ItemType "File" -Value "This is the initial content of the file."
```

Create with forcing directory creation:
```powershell
ni -Path "C:\path\to\directory" -Name "example.txt" -ItemType "File" -Force
```

Redirecting output to create a new file:
```powershell
"This is the initial content of the file." > "example.txt"
```

Or the result of a command:
```powershell
Get-Process > "processes.txt"
```

## File Exporting
### Export-Csv - Export data to a CSV file
This command exports data to a CSV file, allowing you to save structured data in a tabular format.
```powershell
<command> | Export-Csv -Path <file_path> -NoTypeInformation
```

Example, this command exports the output of the `Get-Process` cmdlet to a CSV file named "processes.csv":
```powershell
Get-Process | Export-Csv -Path "processes.csv" -NoTypeInformation
```

### Out-File - Write output to a file
This command writes the output of a command to a file, allowing you to save the results for later use.
```powershell
<command> | Out-File -FilePath <file_path>
```

Example, this command writes the output of the `Get-Process` cmdlet to a file named "processes.txt":
```powershell
Get-Process | Out-File -FilePath "processes.txt"
```

## System Administration and Processes
### hostname - Display the system hostname
This command displays the hostname of the system, which is the unique name assigned to the computer on a network.
```powershell
hostname
```

### systeminfo - Display system information
This command displays detailed information about the system, including the operating system version, hardware configuration, and installed updates.
```powershell
systeminfo
```

### Get-Process - Display running processes
This command displays a list of running processes on the system, including their process IDs, names, and resource usage.
```powershell
Get-Process
```

### Stop-Process - Terminate a process
This command terminates a specified process by its name or process ID.
```powershell
Stop-Process -Name <process_name>
```
Example, this command terminates a process named "notepad":
```powershell
Stop-Process -Name "notepad"
```

### Start-Process - Start a new process
This command starts a new process or application, allowing you to launch programs from the command line.
```powershell
Start-Process -FilePath <application_path>
```

### Get-Service - Display system services
This command displays a list of system services, including their status (running, stopped, etc.) and other details.
```powershell
Get-Service
```

Or, to display a specific service:
```powershell
Get-Service -Name <service_name>
```

### Restart-Service - Restart a service
This command restarts a specified service, allowing you to stop and start it again.
```powershell
Restart-Service -Name <service_name>
```

## Networking
### Test-Connection - Test network connectivity
This command tests network connectivity to a specified host or IP address, similar to the ping command.
```powershell
Test-Connection -ComputerName <host_or_ip_address>
```

Example, this command tests network connectivity to www.google.com:
```powershell
Test-Connection  www.google.com
```

### Get-NetIPAddress - Display network configuration
This command displays the network configuration of the system, including IP addresses, subnet masks, and default gateways.
```powershell
Get-NetIPAddress
```

## Help and Documentation
### Get-Help - Display help information
This command displays help information for a specified cmdlet or command, providing details about its usage, parameters, and examples.
```powershell
Get-Help <cmdlet_or_command_name>
```
Example, this command displays help information for the `Get-Process` cmdlet:
```powershell
Get-Help Get-Process
```

### Get-Command - List available commands
This command lists all available cmdlets, functions, and scripts in the current session, allowing you to explore the available commands.
```powershell
Get-Command
```
With a specific name or pattern:
```powershell
Get-Command <name_or_pattern>
```
Example, this command lists all commands that start with "Get-":
```powershell
Get-Command Get-*
```
Note: * is a wildcard character that can be used to match multiple characters in a command name.

Example of getting all commands that contain "Process":
```powershell
Get-Command *Process*
```

### Get-Member - Display object properties and methods
This command displays the properties and methods of an object, allowing you to explore its structure and capabilities.
```powershell
Get-Member -InputObject <object>
```
Example, this command displays the properties and methods of the output of the `Get-Process` cmdlet:
```powershell
Get-Process | Get-Member
```
