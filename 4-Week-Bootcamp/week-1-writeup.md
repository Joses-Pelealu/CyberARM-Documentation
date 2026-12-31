# OverTheWire Bandit Level 0-10

- Platform: OverTheWire.org
- Wargame: Bandit
- SSH Information: 
    - Host: bandit.labs.overthewire.org
    - Port: 2220
> **How to use this guide:** This guide should only be used if you're **REALLY** stuck! We encourage you guys to try these levels first before reading this guide. Use the `Tools/Concepts` if you need a hint, and open `Commands Used` if you really get stuck. Good luck!! :)

## Level 0 -> Level 1
 
### Goal
Obtain the password that is stored in a file called `readme`. 

### Tools/Concepts 
- `ssh`
- `ls`
- `cat`

### Walkthrough & Why it Works
SSH (Secure Shell) is a protocol used to securely log into and run commands on a remote machine over a network.
This means that you're able to connect to a remote machine, such as bandit.labs.overthewire.org, to find the file in the user's home directory on that remote machine. The user's name is already provided in the description, it being "bandit0".
OverTheWire also gives us the port for the SSH connection. Usually, the port used in SSH connection is port 22. But in this case, the port provided is 2220. 
Then we can just put it all together using the format:
```bash
ssh [user@]hostname [-p port]
```
Wanna know how I got the ssh command format? Try typing `man ssh`. The brackets in linux notation just mean it's optional, don't type the brackets themselves :)

Once connected, and for the first time only, you will be prompted with
```text
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
Which is basically SSH asking if you trust this server's identity. To continue, type `yes`, and enter.

Then you will be prompted with this
```text
bandit0@bandit.labs.overthewire.org's password: 
```
The password is also `bandit0`, so you just need to type bandit0. 
> **Note:** Whenever you type passwords into these types of prompts, the password will not show up when you're typing-this prevents people from looking at your password.

After you log in, this will appear
```text
bandit0@bandit:~$ 
```
Let's break this down
- `bandit0` : this is the user in the machine that you logged into 
- `bandit` : this is the hostname of the machine
- `~` : this means you're currently in the home directory
- `$` : this means it's the standard user prompt (you ain't the root)

That makes it clear that you're successfully connected to the machine as bandit0.

Use the `ls` command, which stands for list, to display the files inside of the current directory. Why use `ls` immediately? Whenever you successfully gain access to a machine, your first instinct should immediately be enumeration (or to look around inside).
This should output:

```text
readme
```

And then you can use the `cat` command, which stands for concatenate, to see the contents inside of the `readme` file. Try running `cat <filename>`.

The password should display after you run the `cat` command. Make sure to save the password in a text file because it will be used for the next level.

To exit the machine, you can type `exit` and the ssh session will stop.

### Commands Used
<details>
<summary>Click to see</summary>

1. `ssh bandit0@bandit.labs.overthewire.org -p 2220`
2. `ls`
3. `cat readme`
4. `exit`

</details>

### Takeaway
- Remote Access: Use `ssh` to securely connect to remote machines, and `exit` to close the session.
- Enumeration: Apply enumeration whenever you gain access to a machine
- Shell prompt: Always read your shell prompt, like `bandit0@bandit:~$` to be aware of which machine and directory you're currently in.
- Understand commands: Use `man <command>` to check for syntax and flags (press `q` to quit)

## Level 1 -> Level 2

### Goal
Obtain the password that is stored in a file called `-` that's located in the home directory. 

### Tools/Concepts
- `ssh`
- `ls`
- `cat`
- dashed filename

### Walkthrough & Why it Works
Just like the previous level, we'll be using `ssh` to access the machine. But now, we'll be accessing it with the username "bandit1" and the password being the previous level's password that we just found. 

After running the command and inputting our new password, we'll be in a familiar shell prompt, `bandit1@bandit:~$`.

Remember enumeration? Find out what's inside the home directory. Hint: It's the exact same command used in the previous level.

You will find out that there's only one file called `-` in the home directory.

Try seeing the contents inside using the command we used in the previous level, `cat`.

If you tried running the command `cat -`, the output might not be as you expected. Instead, the `cat` program will run as if you ran `cat` by itself without any filenames attached to it. Linux usually uses `-` as a flag/option, like `-p` in `ssh -p 2220`. For `cat`, `-` is used for standard input, which means "Read from the keyboard, since I'm not provided a file". So when you type something and you press enter, the same thing you typed will be displayed back. You can actually see where this is explained using `man cat`.

> **Note:** To escape these types of situations, press `Ctrl+C` to cancel or kill the running command.

The workaround is to specify the file's path, rather than just its name. This means we can include `.`, which means the current directory, inside of the argument. Keep in mind that a directory inside of another directory is separated by `/`. So the `-` file's location relative to the user right now would be `./-`.

You may also use `~/-`, because the file is located in the home directory. But the passwords will not always be in `~`.

With that in mind, `cat` should now correctly display the contents of the file and give you the password. 

Don't forget to exit the machine.

### Commands Used
<details>
<summary>Click to see</summary>

1. `ssh bandit1@bandit.labs.overthewire.org -p 2220`
2. `ls`
3. `cat ./-` (or `cat ~/-`)
4. `exit`

</details>

### Takeaway
- Dashed Filenames: Linux treats `-` as a flag, use `./-` to specify the file's path.
- Paths: `/` separates directories. `.` is your current directory and `~` is your home directory.
- Unstuck: press `Ctrl+C` to cancel running commands.

## Level 2 -> Level 3

### Goal
Obtain the password in a file called `--spaces in this filename--` located in the home directory.

### Tools/Concepts
- `ssh`
- `ls`
- `cat`
- spaces in filenames

### Walkthrough & Why it Works
Access the machine with user `bandit2` using the password from the previous level.

Once you're logged in, apply enumeration and find out what's inside the home directory.

The only file that's inside the home directory should be `--spaces in this filename--`. 

First instinct is to use the previous trick by utilizing the file's path using `./`, because the first character of the file is `-`. This would be correct!!

But there's a slight problem: you will not be able to use `cat` correctly, since Linux treats whitespace as argument separators. Referencing files and even folders with gaps/spaces will cause errors.

You can deal with these files by using quotes, backslashes or simple tab completion.

If you run `cat ./--spaces in this filename--`, `cat` will think you're asking it to open 4 files: `./--spaces`, `in`, `this`, `filename--`!

Instead, you can use quotes like `"./--spaces in this filename--"` as an argument, use backslashes directly before each space character like `./--spaces\ in\ this\ filename--`, or press tab to autocomplete the filename. 

> **Try me!** Type `cat ./-` and press tab. Your terminal will automatically complete the filename. This is a very useful feature that your terminal has.

With this trick, `cat` should now recognize the file as a single argument and print out the password. Save it and close the session.

### Commands Used
<details>
<summary>Click to see</summary>

1. `ssh bandit2@bandit.labs.overthewire.org -p 2220`
2. `ls`
3. `cat ./--spaces\ in\ this\ filename--` or `cat "./--spaces in this filename--"`
4. `exit`

</details>

### Takeaway
- Spaces in Filenames: Spaces separate arguments in the terminal. Use quotes to wrap paths (`"./file name"`) or escape spaces with backslash (`\`).
- Tab Completion: Press `Tab` to autocomplete filenames in the terminal.
- Multiple Concepts: Challenges often combine concepts, like utilizing `./` and quoting/escaping for spaces.

## Level 3 -> Level 4

### Goal
Obtain the password in a hidden file in the `inhere` directory

### Tools/Concepts
- `ssh`
- `ls`
- `cd`
- `cat`
- hidden files

### Walkthrough & Why it Works
Connect to the machine with `bandit3` as the user and the password obtained from the previous level.

Once connected, apply enumeration and you'll find that there is a directory/folder called `inhere`. You might catch that the text displaying `inhere` is slightly different from normal files. This is how you can differentiate between files and directories.

To look at the `inhere` directory, the `cd` command, which stands for "change directory", can help you. By referencing the directory as an argument, your current directory will be changed into the directory that's being referenced. 

> **Tip:** Pay attention to the shell prompt! It tells you exactly where you are. After running the command, the shell prompt will appear as `bandit3@bandit:~/inhere$`. `~/inhere` tells you that you're currently in the `inhere` directory inside of the home directory.

After you changed your directory, apply enumeration again. But somehow nothing appears? Let's take a look at the description of the Level. "...stored in a **hidden** file". What does that mean?

In Linux, hidden files or "dotfiles" are files or directories whose names start with a `.`. When a filename starts with `.`, terminal commands like `ls` ignore it by default. They are usually used to prevent clutter and accidental edits. Examples for dotfiles are `.config/`, `.ssh/`, and `.git/`. 

Now how exactly can we *see* these hidden files? Remember flags? The `ls` command has a specific flag that can display all of the files in a directory. Try searching the flag using `man ls` and use it to find the file!

After running the `ls` command with the flag, the file will appear as `...Hiding-From-You`. But you'll also see directories called `.` and `..`. If you recall from the previous level, `.` means your current directory. But what does `..` mean?

Basically, `..` means your parent directory. So the parent directory of `inhere` is `~`. Running `cd ..` will take you to `~`.

Print out the contents of the file, no gimmicks this time since `-` appears in the middle of the filename :), and save the password.

> **Pro tip:** There's another `ls` flag that might be useful, which is the `-l` flag, which displays detailed info and can tell you which ones are directories by looking for `d` at the start. Combine this with `-a` by doing `ls -la` to display all directories and files, including hidden ones, with detailed info.

Don't forget to exit!

### Commands Used

<details>
<summary>Click to see</summary>

1. `ssh bandit3@bandit.labs.overthewire.org -p 2220`
2. `ls`
3. `cd inhere`
4. `ls -a`
5. `cat ...Hiding-From-You`
6. `exit`
</details>

### Takeaway
- Change directories: Change your current directory with `cd` and your destination as the argument, `cd <dir>` to enter, `cd ..` to go back up a directory.
- Hidden files: Hidden files are files whose names start with `.` and can be seen with `ls -a`

## Level 4 -> Level 5

### Goal
Obtain the password that's stored in the only **human-readable** file in the `inhere` directory.

### Tools/Concepts
- `ssh`
- `ls`
- `cd`
- `file`
- `cat`

### Walkthrough & Why it Works
Connect to the machine with the user `bandit4` and the password from the previous level.

Once connected, apply enumeration and you'll find the `inhere` directory.

Change into the `inhere` directory and apply enumeration again. You will be faced with multiple files with `-` at the start of every file, a concept we already covered. Then let's try using `cat` on one of the files. The output might not be as expected or gibberish. If the file messed up your terminal, type `reset` and press enter.

You can technically get the password by bruteforcing every file and you'll get the password eventually. But what if there are 20 files? Or even 100? Let's think of a smarter way to find the correct file.

In Linux, files can be classified into multiple types called filetypes. Unlike Windows, Linux doesn't only use file extensions (like .txt or .md). A way to find out what type a file is, is to use the `file` command. `file` looks at the actual contents/header bytes inside of the file to tell you what it actually is. Add a filename as an argument to know exactly what its filetype is. But we'll still be running as many commands as there are files. This is where wildcards come in.

A wildcard, symbolized by `*`, is a special character used to match patterns in file or directory names. Say you want to `cat` files ending with `.txt`. Use `cat *.txt` to match all files ending with `.txt` (e.g. helloworld.txt, flag.txt). Try combining this with `file`!

> **Note:** The `-` concept still applies here! Remember the workaround?

The command should list out all of the files along with their filetypes. The filetype you should be looking for is `ASCII text`, because it's the only "human-readable" text.

Use `cat` to print out the password and save it.

Don't forget to exit.

### Commands Used
<details>
<summary>Click to see</summary>

1. `ssh bandit4@bandit.labs.overthewire.org -p 2220`
2. `ls`
3. `cd inhere`
4. `ls`
5. `file ./*`
6. `cat ./-file07`
7. `exit`
</details>

### Takeaway
- Wildcards: Use `*` to match patterns in file or directory names to run commands on multiple files at once.
- Filetypes: Use `file <filename>` to see what type of file it is before running `cat`.
- Work Smarter: Checking files manually works for a small amount of files. But always look for tools, like `file` and wildcards, that can help you.

## Level 5 -> Level 6

### Goal
Obtain the password that's stored in a file in the `inhere` directory and has all of the following properties:
1. human-readable
2. 1033 bytes in size 
3. not executable

### Tools/Concepts
- `ssh`
- `ls`
- `cd`
- `find`
- `cat`

### Walkthrough & Why it Works
Connect to the machine with the user `bandit5` and the password from the previous level. 

Once connected, apply enumeration and you'll find a directory called `inhere`.

Change into that directory and apply enumeration again. You'll find that there are many directories that also contain multiple files.

Since there's no way we're going to check each file, there must be another way to get the file and obtain the path. Look at the description of this problem. What does it mean by the file having 3 properties? We know what human-readable means and we can use `file`. But what about the file being 1033 bytes in size and not executable? We can utilize a tool called `find`. 

`find` is a really useful tool to search for files in a directory. It works by providing a directory as an argument, and using flags to narrow down the files we're searching for, we can find the files that fit the exact criteria given. In this case, we can use the `-type f` flag to find files, `-size` to find files based on their size, and `-executable` to find files that are executable. And yes! You can use multiple flags at the same time. Just separate them after each argument, like `find . -type f -size 10c`, to find 10 byte files in the `.` directory.

> **Tip:** Watch out! in `find`, `b` does **NOT** mean bytes. Use `man find` to search for flags along with their explanations that might help you with your specific use case! Use `/` to easily search and find keywords inside `man`. Or, if you prefer web pages, you can search for command manuals in the internet and find keywords using `Ctrl+F`. Find out how to use `-size` and why we use `c` using the manual! 

But what do we do with `-executable`? You might have already tried looking at the explanations for `-executable`, but how do you find a file that's **NOT** executable? We can utilize the special character `!` to **negate** the use of a flag. Putting `!` before `-executable`, with a space between them, will negate the flag and will print out files that are **not** executable.

Put them all together to make one `find` command and you'll find that there's only one file that fits the criteria from the `find` command, so you don't even need to check multiple files if they're human-readable or not. Of course, you can verify if they are by using the `file` command on the file.

`cat` the file, save the password, and don't forget to exit.

> **Pro Tip:** If the `find` command actually prints out a dozen files, You can use the `-exec` command to execute a command *inside* of the `find` command. This means we can use `file` to check the output of the `find` command by running `find <dir> [-flags] -exec file {} +`. `{}` is a placeholder that tells `find` where to put matched file path(s) and `+` appends all the matched file path(s) into one command, essentially running `file <file1> <file2>...`.

### Commands Used
<details>
<summary>Click to see</summary>

1. `ssh bandit5@bandit.labs.overthewire.org -p 2220`
2. `ls`
3. `cd inhere`
4. `find . -type f -size 1033c ! -executable` (or `find . -type f -size 1033c ! -executable -exec file {} +` to instantly know the filetype)
5. `file ./maybehere07/.file2`
6. `cat ./maybehere07/.file2`
7. `exit`
</details>

### Takeaway
- `find` and Stackable flags: Use `find <dir>` with multiple flags, like `-type f` and `-executable`, to search nested directories.
- Negation: Use `!` before a flag to negate the use of the flag.
- `-exec`: Use `-exec <cmd> {} +` to run another command on every matched file path(s) in `find`.

## Level 6 -> Level 7

### Goal
Obtain the password that's stored **somewhere on the server** and has the following properties:
1. Owned by user bandit7
2. Owned by group bandit6
3. 33 bytes in size

### Tools/Concepts
- `ssh`
- `ls`
- `find`
- `cat`
- root directory
- users and groups

### Walkthrough & Why it Works
Connect to the machine with the user `bandit6` and the password from the previous level.

After connecting, apply enumeration. Don't find anything? Don't panic. Maybe it's hidden? Remember the flag for `ls` that displays hidden files? Try that maybe. Nothing else shows up? Now let's look at the description.

"The password for the next level is stored **somewhere on the server**...". Every time we connect to the machine, we always start in the `~` or home directory. But turns out, this is *not* the highest directory in the hierarchy. The highest directory is the root directory, symbolized as `/`. 

Try running `cd ..`. You'll end up in the `/home` directory. Then, try running `cd ..` again. You're finally in the highest directory, the `/` directory. Try running `cd ..` to prove that it's the highest. Anyways, you can try running `ls` to look inside the directory. There should be a bunch of stuff going on in there. They're mostly system files that act as the core directories in the system, like `/var` and `/bin`. Let's utilize the command we used in the previous level to find the file!

Something different from last level's properties is that, now, the file has 2 properties stating that it's owned by **user bandit7** and **group bandit6**. But what do those two mean?

Sometimes when you have a machine/system, different individuals might use the same system. But what if you don't want other people accessing your files? How does the machine know who you are?

Linux manages access through user accounts. Linux can uniquely identify you by using a username and a password to authenticate you into their system. This allows you to access your files and directories. In this example, the file we're searching for is owned by bandit7. There's a specific flag in the `find` command manual that you can search for!

Another concept is user groups. A *user group* or *group* is a collection of users that share characteristics, like file permissions, and in this case, file ownership. A user can actually be in more than one group. Just like the user flag, there's also a specific flag in the `find` manual.

After running the `find` command, don't forget `-size` and the directory being `/`, there will be a block of text that prints out `: Permission denied` for many directories. This means that *we*, as `bandit6`, do not have the permission to read/search those files, except for one file path. Find the file path since that is the file that we're searching for!

> **Pro Tip:** What if we don't wanna search through all of those `Permission denied` lines? Let me introduce a concept of `>`, more specifically `2>`. `>` is a special character that takes an output, like from `find`, and puts it in a file. Let's say I have a `helloworld.txt` that contains "Hello World!". If I run, `cat helloworld.txt > test.txt`, then `cat test.txt`, it outputs the same "Hello World!" from `helloworld.txt`. `2>` redirects error lines to a file. If we redirect the error message to a file that we don't use, like `/dev/null`, which is Linux's "black hole" (anything that goes there is gone), then we're left with the only non-error line. Try it!

`cat` the file and save the password.

Don't forget to exit.

### Commands Used
<details>
<summary>Click to see</summary>

1. `ssh bandit6@bandit.labs.overthewire.org -p 2220`
2. `ls`
3. `find / -size 33c -user bandit7 -group bandit6` or `find / -size 33c -user bandit7 -group bandit6 2> /dev/null`
4. `cat /var/lib/dpkg/info/bandit7.password`
5. `exit`
</details>

### Takeaway
- Root directory: `/` is the highest directory in the hierarchy and usually contains system files.
- Users and groups: Linux uses users and groups to manage access to files and directories that reflect user permissions.
- File permissions: Your current user may not have permission to read or search certain files and directories.
- Linux's black hole: Use `2> /dev/null` to throw away error lines and find the non-error lines.

## Level 7 -> Level 8

### Goal
Obtain the password that's stored in `data.txt` next to the word **millionth**

### Tools/Concepts
- `ssh`
- `ls`
- `grep`

### Walkthrough & Why it Works
Connect to the machine with the user `bandit7` and the password from the previous level. 

Once connected, apply enumeration and you'll find `data.txt`.

Seems easy? Try `cat data.txt`. A huge list of words with potential passwords next to them appears. How do we get the exact password from the list of words? We already got the hint that the password is next to the word **millionth**. Luckily, there's a command that can help us, `grep`. 

`grep`, which stands for Global Regular Expression Print, is a command that's used to print lines that match patterns. It can search for patterns in files. In this case, our pattern is the keyword "**millionth**". Try running `man grep` to understand how it works!

To do this problem, the format of `grep` is `grep <pattern> <file>`. Try running it with **millionth** as the pattern and `data.txt` as the file.

> **Bonus:** The `-i` flag is used for case-insensitive search, used for when you don't know the exact keyword down to the uppercase or lowercase (e.g. `grep -i flag ...`).

The output should display `millionth` along with the password right next to it. Save the password and exit.

> **Pro Tip:** This is a good way to introduce another special character `|`. Pipes, symbolized as `|`, can send the output of one command as the input to another. It allows you to chain multiple commands together. For example, in `cat data.txt | grep millionth`, the output of `cat data.txt`, will be used as an input in `grep millionth`, giving the same output as the command we did before. This concept will be very useful in your CTFs.

### Commands Used
<details>
<summary>Click to see</summary>

1. `ssh bandit7@bandit.labs.overthewire.org -p 2220`
2. `ls`
3. `grep millionth data.txt` (or `cat data.txt | grep millionth`)
4. `exit`
</details>

### Takeaway
- Finding Keywords: Use `grep` to find specific lines by searching for patterns in files (`grep <pattern> <file>`).
- Pipes: Use `|` to chain multiple commands together to do complex tasks without making temporary files. 
- `grep`'s case-insensitive flag: Use `-i` to match patterns if you don't know their case-sensitivity.

## Level 8 -> Level 9

### Goal
Obtain the password that's stored in `data.txt` and is the only line of text that occurs only once.

### Tools/Concepts
- `ssh`
- `ls`
- `uniq`
- `sort`
- pipes (`|`)

### Walkthrough & Why it Works
Connect to the machine with the user `bandit8` and the password from the previous level. 

Once connected, apply enumeration and you'll see `data.txt`. Try using `cat`. A long list of potential passwords should appear. Let's take a look at the description. It says that the password in `data.txt` is the only line of text that occurs only once. To help you a bit, we won't be using `grep` for this, since there are no flags that can help us in `grep`. So what do we use?

`uniq` is a command that's used to report or omit repeated lines. Doesn't seem useful? Try `man uniq` to find the flag that might help us find **unique** lines (lines that aren't repeated). Try running the command.

It will most probably still output a long list of text. Why is that? `uniq` reads input line-by-line and only checks if the current line matches with the line before it. That's why it keeps printing the same long list, because the list itself isn't sorted. 

If only we had a command to *sort* that list to collect the duplicate lines. Luckily, the `sort` command does exactly that. Try `man sort` to figure out how it works and run it on `data.txt`. It will output a sorted list of the passwords we saw before.

> **Bonus:** The `uniq -c` flag counts how many times each line occurs. This will be super helpful for log analysis in CTFs (e.g. `sort access.log | uniq -c | sort -n` to find the most frequent IP).

Now let's use both of these concepts together. How do we do that? Using pipes (`|`) we learned from the previous level! Figure out how to use pipes in order to put the concepts in one command. 

> **Note:** Order matters when using pipes, the left command's output will be the input for the next command. 

Running the command should output the password. Save it and exit the machine.

### Commands Used
<details>
<summary>Click to see</summary>

1. `ssh bandit8@bandit.labs.overthewire.org -p 2220`
2. `ls`
3. `sort data.txt | uniq -u`
4. `exit`
</details>

### Takeaway
- Order in pipelining: The output from the first command will be the input for the next command. So pay attention to the order of the pipelined commands.
- `-u` flag in `uniq`: The `-u` flag checks adjacent lines to figure out whether the line is unique or not. Pair with `sort` to collect the repeated lines to be adjacent with each other.

## Level 9 -> Level 10

### Goal
Obtain the password in `data.txt` in one of the few human-readable strings, preceded by several `=` characters.

### Tools/Concepts
- `ssh`
- `ls`
- `strings`
- `grep`

### Walkthrough & Why it Works
Connect to the machine with the user `bandit9` and the password from the previous level.

Once connected, apply enumeration and you'll find `data.txt`. Try `cat` to see what's inside. It should be a bunch of non-readable characters. And if you try running `file data.txt`, you can see that `data.txt` is a data file (run `reset` if `cat` messes up your terminal). What if we want to see only the characters that we can read? We can utilize a command called `strings`.

`strings` is a command that is able to print out the printable characters in files. By default, it extracts sequences of 4 or more printable characters consecutively from binary/data files. This means that we can use `strings` to print out the human-readable strings that are contained inside `data.txt`.

After running `strings` on the file, we get a bunch of readable strings. You might be able to catch the password by just scrolling through the output. But a better approach is to use `grep` to find the lines that contain `===` (description states the password is preceded by *several* `=` characters). Use pipes (`|`) to run both commands in one line.

> **Pro Tip:** In Forensics and Reverse Engineering, one of the first moves every CTF player tries is running `strings <file> | grep -i flag`. The output of `strings` goes through `grep` that singles out lines with the keyword `flag`, with `-i` ignoring case-sensitivity.

Run the command, save the password, and exit the machine.

### Commands Used
<details>
<summary>Click to see</summary>

1. `ssh bandit9@bandit.labs.overthewire.org -p 2220`
2. `ls`
3. `strings data.txt | grep ===`
4. `exit`
</details>

### Takeaway
- `strings`: Extract readable text (4+ consecutive printable characters) from binary/data files.
- `strings` and `grep` combo: `strings <file> | grep <pattern>` is the classic CTF combo to add to your arsenal.

## Level 10 -> Level 11

### Goal
Obtain the password that's stored in `data.txt`, which contains **base64** encoded data.

### Tools/Concepts
- `ssh`
- `ls`
- `base64`

### Walkthrough & Why it Works
Connect to the machine with the user `bandit10` and the password from the previous level.

Once connected, apply enumeration and you'll find `data.txt`. You won't be dealing with non-readable files in this level. You can check by running `file data.txt`. If you look into the file, you'll find a bunch of random characters. Let's look at the description.

The description states that the password is in `data.txt`, which contains **base64** encoded data. Base64 is an encoding scheme that turns raw bytes into 64 printable ASCII characters. It basically takes every 3 bytes and turns them into 4 chunks (6 bits), where each chunk represents a character. You don't need to worry about translating it manually, because your terminal already provides a command, `base64`, that can do the decoding for you. Find the flag to decode base64 data and run the command!

In real CTFs, you will have to spot **Base64** by yourself! Clues like it containing characters from `A-Z`, `a-z`, `0-9`, `+`, `/`, and `=` or `==` padding at the end, can help you recognize **Base64** in real challenges.

> **Important:** Base64 should **NOT** be used for encryption. Anyone can decode it instantly because it doesn't require a key, which makes it dangerous to use for encryption.

The password should appear after you run the command. Save the password and exit the machine.

### Commands Used
<details>
<summary>Click to see</summary>

1. `ssh bandit10@bandit.labs.overthewire.org -p 2220`
2. `ls`
3. `base64 -d data.txt`
4. `exit`
</details>

### Takeaway
- Base64 Decoding: Use `base64 -d` to decode base64 data to ASCII text that you can read.
- Base64 Recognition: Spot patterns of Base64, like it containing characters from `A-Z`, `a-z`, `0-9`, `+`, `/`, and `=` or `==` padding at the end.
- Encoding ≠ Encryption: Base64 should not be used in encryption because it doesn't have keys, which then can be decoded by anyone.
