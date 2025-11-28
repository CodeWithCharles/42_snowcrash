# Level 01

## Base analysis

Same procedure as Level 01.

Who are we `id` :
```bash
level01@SnowCrash:~$ id
uid=2001(level01) gid=2001(level01) groups=2001(level01),100(users)
```

Anything in our base directory ?
```bash
level01@SnowCrash:~$ ls -la
total 12
dr-x------ 1 level01 level01  100 Mar  5  2016 .
d--x--x--x 1 root    users    340 Aug 30  2015 ..
-r-x------ 1 level01 level01  220 Apr  3  2012 .bash_logout
-r-x------ 1 level01 level01 3518 Aug 30  2015 .bashrc
-r-x------ 1 level01 level01  675 Apr  3  2012 .profile
level01@SnowCrash:~$ pwd
/home/user/level01
```
Nope, and reading the files doesn't give us any infos...
Does the user own any files ?
```bash
level01@SnowCrash:~$ find / -user "$USER" 2>/dev/null
```
The flag user ?
```bash
level01@SnowCrash:~$ find / -user "$USER" 2>/dev/null
```
Nothing... Welp...

## Expand our vision

Then I remembered my courses of cyber when studying before 42, and us wandering through the /etc/passwd... Let's try that ?
```bash
level01@SnowCrash:~$ ls -la /etc/passwd
-rw-r--r-- 1 root root 2477 Mar  5  2016 /etc/passwd
```
Owned by root but others have read access ??
```bash
level01@SnowCrash:~$ cat /etc/passwd | grep level01
level01:x:2001:2001::/home/user/level01:/bin/bash
level01@SnowCrash:~$ cat /etc/passwd | grep flag01
flag01:42hDRfypTqqnw:3001:3001::/home/flag/flag01:/bin/bash
```
(Of course we first read the file till we found something, but for the sake of the length of this readme, I display only important bits here)
Plain password for the flag01 user ? Let's try that then...
```bash
level01@SnowCrash:~$ su flag02
Password: 
su: Authentication failure
```
Nope... We'll have to find something else...

## The hack

(Everything is in the resources folder.)
Browsing on the internet, talking with other students, looking for hacking tools, etc. I've heard about "John the Ripper".
