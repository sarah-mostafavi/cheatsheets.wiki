
### Setting the proxy cmd
git config --global http.proxy http://proxyuser:proxypwd@proxy.server.com:8080

look [here](https://github.com/desktop/desktop/issues/2789).

***


### Adding an existing project to GitHub cmd

$ cd "the path you want to clone the repo"
$ git clone git@gitlab.... (clone with ssh path)  
or  
$ git clone --branch f/v2 git@gitlab...  
$ git status  
$ git diff  
$ git add .  
$ git checkout -b f/v1 # to create a different branch
$ git push  
$ "git commit -m "message" "or "git commit to open it in an editor"
$ "git push -u origin f/v1" or "git push -u origin master" 

-----
$ git add .  
$ git status  
$ git commit -m 'a comment about what it is'
$ git push -f origin master

[git commit commands](https://git-scm.com/docs/git-commit)  


(it'll ask for user pass which is your github user pass. it might not work first couple of times!)

look [here](https://help.github.com/enterprise/2.14/user/articles/adding-an-existing-project-to-github-using-the-command-line/).and [here](https://www.softwarelab.it/2018/10/12/adding-an-existing-project-to-github-using-the-command-line/).