# **Research Activities Related to Project**

This document illustrates the research performed about following topics.

## 1. Git
Git is one of the most widely used version control system which was developed by Linus Torvalds in 2005. Although it has basic commands, it may get complicated in use. So it is important understand the git commands and their meanings. 
First, Git must be downloaded and run in the intended operating system. Git commands can be run from command line or graphical user interface such as SourceTree. Some of the git commands:
* _git init_ : It is used for creating a local repository
* _git log_ : Illustrates all commits from newest to oldest
* _git tag_ : Assigns a tag to a commit
* _git branch_ : Creates a new branch when used with a new branch name, list all branches when used with '-av'
* _git checkout_ : Switch the head branch
* _git add_ : Add changes to the staging area. If it is used with '.' it adds all changes, and it only adds  specific files when their names are written specifically.
* _git commit -m 'message'_ : Commits the latest added changes with a message related to change. It takes the change and adds a commit id, the commit id is unique and it is composed of many features such as committer's info, content, date etc. 
* _git push_ : Used with remote and branch name. It interacts with network and transfers the local changes to the remote.
* _git pull_ : Used with remote and branch name. It gets all the latest changes in the remote and updates the local repository.
* _git fetch_ : Downloads all changes from remote but does not merge to head.
* _git clone_ : Clones an existing repository from remote to local to allow developers to work on it.
* _git status_ : Informs about modified files in repository.
* _git reset_ : Used for discarding changes. Discards all local changes if used with '-hard HEAD', and discards changes between a specified commit to head using '-hard commit'

`In the work and in my personal projects, I have already been working with Git as a version control management tool. I am familiar with many commands, however I mostly use GUI(SourceTree) in the projects I am working, because it is easier to see changes and perform operations with the remote.`

## 2. DBpedia and Wikidata
Both are open knowledge base and built around Wikipedia. DBpedia is fed by Wikipedia and generates Linked Open Data whereas Wikidata creates Linked Open Data to feed Wikipedia documents.
Linked Open Data can be accessed with `SPARQL `query service endpoints which are HTTP based web service.

Wikidata query service -> https://query.wikidata.org/  
To include Wikidata in Java projects (above Java 8), maven dependency of Wikidata toolkit must be added. 
https://www.mediawiki.org/wiki/Wikidata_Toolkit

`Further research and tests with the SPARQL are required.`