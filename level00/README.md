# Level 00

## Base analysis

First of all, we need to know who we are, and which files belong to us.

For that, we run the command `id` :
```bash
level00@SnowCrash:~$ id
uid=2000(level00) gid=2000(level00) groups=2000(level00),100(users)
```
Then, for the files (we hide /dev/null because there will be a lot of errors due to the lack of permission, polluting the output) :
```bash
level00@SnowCrash:~$ find / -user "$USER" 2>/dev/null
```
Nothing too interesting here... Like nothing at all. It's all regular system files...

## Anlysing accounts

But we know there should be accounts for the flags. (flagXX)

Thus, we run :
```bash
level00@SnowCrash:~$ id flag00
uid=3000(flag00) gid=3000(flag00) groups=3000(flag00),1001(flag)
```
And, bingo, there's indeed a user reachable here.
It even has a group "flag". When running :
```bash
level00@SnowCrash:~$ getent group flag
flag:x:1001:flag00,flag01,flag02,flag03,flag04,flag05,flag06,flag07,flag08,flag09,flag10,flag11,flag12,flag13,flag14
```
All flags have an available account, it's not hidden, the subject wasn't lying and it's not custom made accounts.
This gives us a good information for later, but now let's get back to level00.

## Analysing flag00's belongings...

Just like for the level00, let's check if flag00 has any files attached to him :
```bash
level00@SnowCrash:~$ find / -user "flag00" 2>/dev/null
/usr/sbin/john
/rofs/usr/sbin/john
```
Only those two. And they're not different :
```bash
level00@SnowCrash:~$ diff /usr/sbin/john /rofs/usr/sbin/john
level00@SnowCrash:~$
```
If we cat one of them we get :
```bash
level00@SnowCrash:~$ cat /usr/sbin/john
cdiiddwpgswtgt
```
Yup, that's definitely the thing we're looking for. Given the frequency of certain letters, and the fact that it looks relatively simple, I'm going to try a Shift Algorithm called Caesar Cipher.

This website called [dcode.fr](https://www.dcode.fr/chiffre-cesar) will try out multiple shift, and will sort the results based on their entropy. And we get :

```
🠞15 (🠜11)	nottoohardhere
🠞14 (🠜12)	opuuppibseifsf
🠞2 (🠜24)	abggbbunequrer
🠞11 (🠜15)	rsxxsslevhlivi
🠞21 (🠜5)	hinniibulxbyly
🠞8 (🠜18)	uvaavvohykolyl
🠞4 (🠜22)	yzeezzslcospcp
🠞18 (🠜8)	klqqllexoaebob
🠞3 (🠜23)	zaffaatmdptqdq
🠞1 (🠜25)	bchhccvofrvsfs
🠞5 (🠜21)	xyddyyrkbnrobo
🠞25 (🠜1)	dejjeexqhtxuhu
🠞24 (🠜2)	efkkffyriuyviv
🠞22 (🠜4)	ghmmhhatkwaxkx
🠞17 (🠜9)	lmrrmmfypbfcpc
🠞20 (🠜6)	ijoojjcvmyczmz
🠞12 (🠜14)	qrwwrrkdugkhuh
🠞10 (🠜16)	styyttmfwimjwj
🠞19 (🠜7)	jkppkkdwnzdana
🠞16 (🠜10)	mnssnngzqcgdqd
🠞9 (🠜17)	tuzzuungxjnkxk
🠞6 (🠜20)	wxccxxqjamqnan
🠞7 (🠜19)	vwbbwwpizlpmzm
🠞13 (🠜13)	pqvvqqjctfjgtg
🠞23 (🠜3)	fgllggzsjvzwjw
```
Bingo, the first result "nottoohardhere" seems the most likely. (Shift-right 15 || Shift-left 11)
I then run :
```bash
level00@SnowCrash:~$ su flag00
Password:
#Don't forget to launch getflag !
flag00@SnowCrash:~$ getflag
#Check flag.Here is your token : x24tiXXXXXXXXXXXXXXX
flag00@SnowCrash:~$
```

## Level 00, clear... Progress to next level ? (Y/n) : ___
