# Part 2: Pipes, grep, awk, and sed

---

## The Unix Philosophy
Before diving into commands, one idea underpins all of this:

> **Do one thing, and do it well.**

Every command so far does exactly one thing. The real power of the command line comes from *chaining* these small tools together. The output of one command becomes the input of the next. That's what pipes are for.

---

## Pipes

```bash
command1 | command2
```

The `|` character (pipe) takes the output of the left command and feeds it directly into the right command. No intermediate files, no copy-pasting.

```bash
ls -la | less                    # scroll through a long directory listing
cat server.log | grep "ERROR"    # find all error lines in a log file
```

You can chain as many pipes as you want:

```bash
cat server.log | grep "ERROR" | less
```

Read it left to right: print the file → keep only lines with "ERROR" → let me scroll through them.

---

## Redirection

Related to pipes, redirection lets you send output to a file instead of the screen.

```bash
echo "hello" > file.txt       # write to file (overwrites)
echo "hello" >> file.txt      # append to file (keeps existing content)
cat file.txt < input.txt      # feed a file as input to a command
```

> `>` destroys whatever was in the file before. `>>` is safer when you want to add to something.

---

## grep - Find Lines That Match

```bash
grep "pattern" file.txt
```

**Global Regular Expression Print.** Searches for a pattern in a file and prints every matching line.

```bash
grep "ERROR" server.log               # find all lines containing ERROR
grep -i "error" server.log            # case-insensitive
grep -n "ERROR" server.log            # show line numbers
grep -r "TODO" ./src                  # search recursively through a folder
grep -v "DEBUG" server.log            # show everything EXCEPT debug lines
grep -c "ERROR" server.log            # count matching lines
```

### With Pipes

```bash
ls -la | grep ".md"                   # find all markdown files in a listing
cat server.log | grep "ERROR" | grep -v "404"   # errors, excluding 404s
```

### Basic Patterns

```bash
grep "^Error" file.txt        # lines that START with Error
grep "done$" file.txt         # lines that END with done
grep "er.or" file.txt         # . matches any single character
```

`grep` accepts patterns, not just exact words.

---

## awk - Process Columns of Data

`grep` finds lines. `awk` works with the *fields within* those lines. It's kind of like a column picker for structured text.

By default, `awk` splits each line on whitespace and gives you `$1`, `$2`, `$3`... for each column.

```bash
awk '{print $1}' file.txt         # print the first column of every line
awk '{print $1, $3}' file.txt     # print first and third columns
```

### Example

```bash
ls -la | awk '{print $1, $9}'     # show just permissions and filename
```

Running `ls -la` gives you something like:
```
-rwxr-xr-x  1 yourname staff 4096 Apr 6 script.sh
```

`$1` is the permissions, `$9` is the filename. `awk` lets you extract exactly what you care about.

```bash
awk '{print $NF}' file.txt        # $NF = last column, however many there are
awk 'NR==3' file.txt              # print only line 3 (NR = line number)
awk 'NR>=2 && NR<=5' file.txt     # print lines 2 through 5
```

### With a Custom Delimiter

Files like CSVs use commas instead of spaces:

```bash
awk -F',' '{print $1, $2}' data.csv     # -F sets the field separator
```
---

## sed - Find and Replace in Text

`sed` is a **stream editor**. You pipe text into it, give it a substitution rule, and it outputs the modified text. Most commonly used for find-and-replace.

```bash
sed 's/old/new/' file.txt              # replace first occurrence per line
sed 's/old/new/g' file.txt            # replace ALL occurrences (g = global)
sed 's/old/new/gi' file.txt           # case-insensitive replace
```

The pattern is `s/find/replace/flags`. The `s` stands for substitute.

### Example

```bash
echo "Hello World" | sed 's/World/Bash/'
# → Hello Bash

cat config.txt | sed 's/localhost/production-server/g'
# → replaces every occurrence of localhost
```

### Editing a File In-Place

By default `sed` prints to the screen — it doesn't touch the original file. To actually modify the file:

```bash
sed -i 's/old/new/g' file.txt         # edit file in place (Linux)
sed -i '' 's/old/new/g' file.txt      # edit file in place (macOS)
```

> The empty `''` after `-i` on macOS is just how it works there — a quirk worth knowing because it trips people up.

### Deleting Lines

```bash
sed '/pattern/d' file.txt             # delete all lines matching pattern
sed '3d' file.txt                     # delete line 3
```

---

## Putting It All Together

This is where it clicks. Real command-line work is combining these tools:

```bash
# Find all ERROR lines in a log, extract the timestamp (first column), 
# remove duplicates, and save to a file
cat server.log | grep "ERROR" | awk '{print $1}' | sort | uniq > error-times.txt
```

```bash
# List all .md files in a project, show only filenames, sorted
find . -name "*.md" | awk -F'/' '{print $NF}' | sort
```

```bash
# Replace a URL across every config file in a folder
sed -i '' 's/staging.example.com/example.com/g' config/*.txt
```

You won't always write these from scratch — you'll build them up piece by piece, running each step and checking the output before adding the next pipe. That's exactly how experienced developers use this.

---

## Cheat Sheet

| Command | What it does |
|---|---|
| `cmd1 \| cmd2` | Pipe output of cmd1 into cmd2 |
| `> file` | Redirect output to file (overwrite) |
| `>> file` | Redirect output to file (append) |
| `grep "x" file` | Find lines matching x |
| `grep -i` | Case-insensitive search |
| `grep -r` | Search recursively |
| `grep -v` | Invert match (exclude) |
| `awk '{print $1}'` | Print first column |
| `awk -F','` | Set field separator |
| `sed 's/a/b/g'` | Replace a with b globally |
| `sed -i` | Edit file in place |

---