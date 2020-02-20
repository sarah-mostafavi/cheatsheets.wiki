
### Setting the proxy cmd
git config --global http.proxy http://proxyuser:proxypwd@proxy.server.com:8080

look [here](https://github.com/desktop/desktop/issues/2789).

***


### Adding an existing project to GitHub cmd

$ git add .  
$ git status  
$ git push  
$ git push file_name  
$ git push origin master  
$ git commit -m 'a comment about what it is'   
$ git commit -A  

-----
$ git add .  
$ git status  
$ git commit -m 'a comment about what it is'
$ git push -f origin master

[git commit commands](https://git-scm.com/docs/git-commit)  


(it'll ask for user pass which is your github user pass. it might not work first couple of times!)

look [here](https://help.github.com/enterprise/2.14/user/articles/adding-an-existing-project-to-github-using-the-command-line/).and [here](https://www.softwarelab.it/2018/10/12/adding-an-existing-project-to-github-using-the-command-line/).