* Good [article](https://www.linuxjournal.com/content/understanding-bash-elements-programming) to start knowing about BASH

* A Shell [Tutorial](https://www.shellscript.sh/index.html)

* A cheatsheet [website](https://devhints.io/).
* Information about [Linux](http://www.linfo.org/).



`Type`: The Bash command `type `indicates whether the command in front of is a builtin or not

    `$ type echo`

    `echo is a shell builtin`


[`ls -al`](https://unix.stackexchange.com/questions/103114/what-do-the-fields-in-ls-al-output-mean) 

`ls --help` : a short help

`man ls`: full description



`?` : At any point in a Bash session, this variable contains the return value of the last executed command. (0 means success, any other value is failure) `$ echo $?`