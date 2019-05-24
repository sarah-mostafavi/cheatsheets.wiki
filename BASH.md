* Good [article](https://www.linuxjournal.com/content/understanding-bash-elements-programming) to start knowing about BASH

* A Shell [Tutorial](https://www.shellscript.sh/index.html)

* A cheatsheet [website](https://devhints.io/).
* Information about [Linux](http://www.linfo.org/).



`Type`: The Bash command `type `indicates whether the command in front of is a builtin or not

    $ type echo

    echo is a shell builtin


[`ls -al`](https://unix.stackexchange.com/questions/103114/what-do-the-fields-in-ls-al-output-mean) 

`ls --help` : a short help

`man ls`: full description



`?` : At any point in a Bash session, this variable contains the return value of the last executed command. (0 means success, any other value is failure) `$ echo $?`



`/bin/sh` : the standard location for Bourne shell on just about every Unix system.

`#` : comment

`#!` : exception for the very first line. This is a special directive which Unix treats specially. It means that even if you are using csh, ksh, or anything else as your interactive shell, that what follows should be interpreted by the Bourne shell. `#!/bin/sh`


`top`


`ln -s /mnt/c/Users/@@@/Documents`
`ls -a`
`ls -l`
`ls -al`
`ls -alt`

`alias`

``nano .bashrc``

``sudo apt-get``

``../``


`history`


### creating and executing a bash file- 101:
[here](https://www.tldp.org/LDP/Bash-Beginners-Guide/html/sect_02_01.html) and [here](https://www.youtube.com/watch?v=Djgrtlv4cng)

`$ mkdir trying`

`$ ls`

`$ vim bash01.sh`

_i_ key: Insert

( `!#/bin/bash/`

`echo "Hello Hello"`)

_esc_ key

type `:x` to save

`$ ls -l`

look/edit queries:
vim query.hql  
:x   
:i   

rename: 
mv @@@t.txt ./A/@@@.txt  
mv a b  


the file is not executable.

you have to make it executable using `$ chmod +x bash01.sh` or `$ chmod u+x bash01.sh` depending on your use.

running `$ ls -l `will show that the file is executable and green.

then run the file using `$ ./bash01.sh`

you have to add the directory to the contents of the PATH variable to make it work without the `./` 

`$ export PATH="$PATH:~/<folder name>"`

now just writing `$ bash01.sh ` would work.


`$ bash bin/bash01.sh `

in this case the file does not have to be executable. you're forcing it to be executable.


