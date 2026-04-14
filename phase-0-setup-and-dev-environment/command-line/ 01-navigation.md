# Part 1: Navigating Files, Directories & Permissions

---

## The Filesystem

The computer organizes everything in a tree structure. At the very top is the **root**, written as `/`. Every file and folder on your system lives somewhere inside it.

```
/
├── home/
│   └── yourname/
│       ├── Documents/
│       └── Projects/
├── etc/
└── usr/
```

On macOS the root is the same `/`, but your personal files live under `/Users/yourname` instead of `/home/yourname`. On Linux it's `/home/yourname`.

## Commands

## Where Am I?
```bash
pwd
```

**Print Working Directory.** Tells you exactly where in the filesystem you currently are. Always a good first command when you open a terminal and aren't sure where you landed.
```
/home/yourname
```

## What's in Here?
```bash
ls
````

**List.** Shows the contents of your current directory.
```bash
ls -l        # detailed view: permissions, size, date
ls -a        # show hidden files (files starting with .)
ls -la       # both combined
```

Hidden files start with a `.` - things like `.gitignore`, `.env`, or `.bashrc`. They don't show up with a plain `ls`.

---

## Moving Around
```bash
cd Documents          # go into Documents folder
cd ..                 # go up one level
cd ~                  # go to your home directory, no matter where you are
cd -                  # go back to wherever you just were
```

`~` is shorthand for your home directory (`/home/yourname` or `/Users/yourname`). 

---

## Creating Things
```bash
mkdir projects                  # create a folder called projects
mkdir -p projects/web/css       # create nested folders in one go

touch index.html                # create an empty file
```

`-p` on `mkdir` means "make parent directories too, don't complain if they already exist." 

---

## Copying, Moving, Deleting
```bash
cp file.txt backup.txt          # copy a file
cp -r folder/ backup/           # copy a whole folder (-r = recursive)

mv file.txt Documents/          # move a file
mv old-name.txt new-name.txt    # rename a file (same command)

rm file.txt                     # delete a file
rm -r folder/                   # delete a folder and everything in it
```

> **There is no trash bin.** `rm` is permanent. Be careful, especially with `rm -r`.

---

## Reading Files
```bash
cat file.txt          # print entire file to screen
less file.txt         # scroll through a file (q to quit)
head file.txt         # first 10 lines
tail file.txt         # last 10 lines
tail -f log.txt       # live-follow a file as it updates (can be useful for logs)
```

---

## Permissions

Every file in Linux/macOS has permissions that control who can read, write, or execute it. Run `ls -l` and you'll see something like this:
```
-rwxr-xr--  1 yourname staff  4096 Apr 6 10:00 script.sh
```

That first column is the permission string. Break it down:
```
- rwx r-x r--
│ │   │   └── others: read only
│ │   └────── group: read + execute
│ └────────── owner: read + write + execute
└──────────── file type (- = file, d = directory)
```

Each group of three is **r** (read), **w** (write), **x** (execute) or `-` if that permission is absent.

### Changing Permissions
```bash
chmod +x script.sh        # make a file executable
chmod 755 script.sh       # set exact permissions using numbers
chmod -R 755 folder/      # apply recursively to a folder
```

The numbers map to permission combinations:

| Number | Permissions | Meaning |
|--------|-------------|---------|
| 7 | rwx | read, write, execute |
| 6 | rw- | read, write |
| 5 | r-x | read, execute |
| 4 | r-- | read only |

So `755` means: owner gets full access, everyone else can read and execute but not write.


### Changing Ownership
```bash
chown yourname file.txt           # change owner
chown yourname:staff file.txt     # change owner and group
sudo chown root file.txt          # change owner to root (needs sudo)
```

### sudo
```bash
sudo some-command
```

**Super User Do.** Runs a command as the system administrator (root). You'll need it when modifying system files or installing things globally. It will ask for your password.

> Don't get into the habit of throwing `sudo` in front of everything. Use it only when you actually need elevated permissions.

---

| Command | What it does |
|---|---|
| `pwd` | Print current directory |
| `ls -la` | List all files with details |
| `cd folder` | Enter a directory |
| `cd ..` | Go up one level |
| `cd ~` | Go home |
| `mkdir -p path` | Create nested directories |
| `touch file` | Create an empty file |
| `cp -r src dst` | Copy file or folder |
| `mv src dst` | Move or rename |
| `rm -r folder` | Delete folder permanently |
| `cat file` | Print file contents |
| `less file` | Scroll through a file |
| `tail -f file` | Follow a live file |
| `chmod +x file` | Make executable |
| `sudo command` | Run as administrator |

---
