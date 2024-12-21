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
