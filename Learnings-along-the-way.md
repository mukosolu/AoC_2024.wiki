# 1. Downloading advent of code input using vscode tasks.json: 

Assumptions: only works if the folders are named with the ID of the day i.e. 1, 2, etc

`{
   "type": "shell",
   "label": "wget: get input",
   "command": "wget",
   "args": [
   "https://adventofcode.com/2024/day/${fileDirnameBasename}/input",
   "--no-cookies",
   "--header",
   "Cookie:session="your cookie session ID"
   ],
   "options": {
      "cwd": "${fileDirname}"
   },
   "group": "none",
   "detail": "wget https://adventofcode.com/2024/day/?/input ",
   "problemMatcher": []
   }`

resources used to understand what the different sections of tasks.json meant: https://code.visualstudio.com/Docs/editor/tasks.

How i figured out i needed wget: someone else asked on reddit: https://www.reddit.com/r/adventofcode/comments/r7xsn9/retrieving_input_data_files_outside_of_a_browser/

# 2. closing files
I tried
`defer close(f)`
in a module function to see if main would close files after its execution.
It did not work. the file was closed just after the opening function exited.
Is my current solution any good? no idea.
I return the file object back from the module alongside the scanner and run defer close on that file object in main.

# 3. Bufio
Starting with https://gobyexample.com/reading-files, there's a brief mention of this file manipulator.
The package module provided more information with more useful examples: https://pkg.go.dev/bufio#Scanner with a scanner example on how to get a wordcount which shows how to use "ScanWords" and set the split functions.

# 4. Channels don't quite work the way I thought
Now I am no longer sure how I thought Go Concurrency worked but it seems like a normal run of sequential work which can be planned by the system to run on multiple CPUs in whatever sequence works best. I think I thought before that it was more "same time execution" rather than "scheduled but not dependent execution". Hmm

# 5. Go Modules
VSCode messed up a bit. I spent too much time trying to figure out why my go.mod file might not be working not realising there is a quirk with vscode and you have to save a file or wait for it to refresh. I also missed some vital information about replacing and requesting packages.


