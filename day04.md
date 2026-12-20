# Day 4 : Text Processing, Redirection, Piping & Special Permissions

## Redirection & Pipes
- `>` : Redirects command output into a file, creating the file or overwriting existing content (e.g., `echo "User Rishabh logged in" > test.log`).
- `>>` : Appends command output to the end of a file without overwriting existing lines (e.g., `echo "ERROR: Database failed" >> test.log`).
- `|` (Pipe) : Sends the standard output of one command directly as the input to the next command (e.g., `grep "User" test.log | wc -l`).

## Text Filtering & Manipulation Commands
- `grep "pattern" file` : Searches inside a file and prints only the lines matching the specified word or pattern (e.g., `grep "ERROR" test.log`).
- `wc -l` : Counts the total number of lines in a file or piped output (e.g., `grep "User" test.log | wc -l` outputs `2`).
- `awk '{print $N}'` : Splits lines by whitespace and extracts specific columns/words (`$1` = 1st word, `$2` = 2nd word, `$NF` = last word).
  - Example: `grep "User" test.log | awk '{print $2}'` prints only the usernames (`Rishabh`, `Amit`).
- `sed 's/old/new/' file` : Stream editor for find-and-replace on text without opening an editor.
  - Preview only (does not modify file): `sed 's/User/Member/' test.log`
  - Edit file directly in place (`-i`): `sed -i 's/User/Member/' test.log`
  - Replace all matches on every line (`g` flag): `sed 's/old/new/g' file`

- `tar -czf archive.tar.gz file1 file2` : Archives and compresses multiple files into a single `.tar.gz` file to save space (e.g., `tar -czf backup.tar.gz test.log notes.txt`).
- `*` (Wildcard) : Matches any characters in a filename pattern to run a command on all matching files at once (e.g., `ls *_2023-*.log` lists all log files from 2023).
- `sudo dmesg` : Prints kernel ring buffer messages, useful for checking hardware, driver, and boot-related logs/errors.
- `grep -E 'pattern1|pattern2' file` : Searches for lines matching either pattern using extended regex, where `|` means OR (e.g., `grep -E 'ERROR|WARNING' test.log`).
- `chmod g+s directory` (SetGID) : Sets the Set Group ID special permission on a directory so new files created inside it automatically inherit the directory's group (e.g., `chmod g+s phoenix_project/src` makes new files inherit the `developers` group).
