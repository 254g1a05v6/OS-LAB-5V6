# Experiment 1(a): Practicing Basic UNIX Commands

## Aim
To practice basic UNIX commands.

## 1. GENERAL COMMANDS

```bash
# 1. Display current date and time
date
```

# Output:
![Date](images/date.png)

```bash
# 2. Display date only
date +%D
```
# Output:
![Date](images/date%25d.png)

```bash
# 3. Display time only
date +%T
```

# Output:
![Time](images/date%25t.png)

```bash
# 4. Display year
date +%Y
```

# Output:
![Year](images/date%25y.png)

```bash
# 5. Display hour
date +%H
```

# Output:
![Hour](images/date%25h.png)

```bash
# 6. Display current month calendar
cal
```

# Output:
![Calendar](images/cal.png)

```bash
# 7. Display calendar of a year
cal 2026
```

# Output:
![Year Calendar](images/calyear.png)

```bash
# 8. Display calendar of a specific month and year
cal jan 2027
```

# Output:
![Month Calendar](images/calmonth.png)

```bash
# 9. Display all logged-in users
who
```

# Output:
![Who](images/who.png)

```bash
# 10. Display current user details
who am i
```

# Output:
![Who Am I](images/whoami.png)

```bash
# 11. Display terminal name
tty
```
# Output:
![TTY](images/tty.png)

```bash
# 12. Display operating system
uname
```

# Output:
![Uname](images/uname.png)

```bash
# 13. Display kernel version
uname -r
```

# Output:
![Kernel Version](images/uname-r.png)

```bash
# 14. Display node name
uname -n
```

# Output:
![Node Name](images/uname-n.png)

```bash
# 15. Display given text
echo "Hello World"
```

# Output:
![Echo](images/echotxt.png)

```bash
# 16. Display home directory
echo $HOME
```

# Output:
![Home](images/echohome.png)

```bash
# 17. Basic calculator
bc
```

# Output:
![Calculator](images/bc.png)

```bash
# 18. Print a file
lp file1
```

# Output:
![LP](images/lp.png)

```bash
# 19. Display manual of a command
man ls
```

# Output:
![Manual](images/man.png)

```bash
# 20. Display command history
history
```

# Output:
![History](images/history.png)

```bash
# 21. Exit
exit
```

# Output:
![Exit](images/exit.png)
```

## 2. DIRECTORY COMMANDS

```bash
# 22. Display present working directory
pwd
```

# Output:
![PWD](images/pwd.png)

```bash
# 23. Create a directory
mkdir dir
```

# Output:
![Mkdir](images/mkdir.png)

```bash
# 24. Create multiple directories
mkdir dir1 dir2
```

# Output:
![Multiple Directories](images/mkdir1.png)

```bash
# 25. Change directory
cd subdir
```

# Output:
![CD](images/cddir.png)

```bash
# 26. Switch to home directory
cd
```

# Output:
![Home Directory](images/cd.png)

```bash
# 27. Switch to root directory
cd /
```

# Output:
![Root Directory](images/cd1.png)

```bash
# 28. Move to parent directory
cd ..
```

# Output:
![Parent Directory](images/cd2.png)

```bash
# 29. Remove empty directory
rmdir subdir
```

# Output:
![Rmdir](images/rmdir.png)
```
## 3. FILE COMMANDS

```bash
# 30. Create a file with contents
cat > file1
```

# Output:
![Create File](images/cat1.png)

```bash
# 31. Display file contents
cat file1
```

# Output:
![Display File](images/cat2.png)

```bash
# 32. Append contents to a file
cat >> file1
```

# Output:
![Append File](images/cat3.png)

```bash
# 33. Copy a file
cp file1 file2
```
# output:
![copy](images/cpsrc.png)
```bash
# 34. Copy with confirmation
cp -i file1 file2
```
![copy-1](images/cp-i.png)

```bash
# 35. Copy directory recursively
cp -r dir1 dir2
```
![copy-2](images/cp-r.png)
```bash
# 36. Rename a file
mv file1 file2
```
![old](images/mv.png)
```bash
# 37. Move multiple files to a directory
mv f1 f2 f3 dir
```
![move](images/mv1.png)

```bash
# 38. Remove a file
rm file1
```
![Remove](images/rm.png)
```bash
# 39. Remove all non-hidden files
rm *
```
![Remove](images/rm1.png)
```bash
# 40. Remove files and directories recursively
rm -r *
```
![Remove](images/rm2.png)

```bash
# 41. List files and directories
ls
```
![list](images/ls1.png)

```bash
# 42. Check a file or directory
ls file1
```
![list](images/ls2.png)

```bash
# 43. List files matching a pattern
ls name*
```
![list](images/ls3.png)

```bash
# 44. List hidden files
ls -a
```
![list](images/ls4.png)

```bash
# 45. List directory contents in columns
ls -x dir
```
![list](images/ls5.png)
```bash
# 46. Recursive listing
ls -R
```
![list](images/ls6.png)

```bash
# 47. Long listing
ls -l
```
![list](images/ls7.png)
```bash
# 48. Compare two files
cmp file1 file2
```
![Compare](images/cmp.png)
```bash
# 49. Count lines, words and bytes
wc file1
```
```bash
# 50. Change file permissions
chmod 740 file1
```
# Output:
![All File](images/chmod.png)

## Result
Thus, the basic UNIX commands were practiced and their outputs were verified successfully.
