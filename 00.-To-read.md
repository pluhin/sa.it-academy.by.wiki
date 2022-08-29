# References and links

## Agile, Scrum, XP

- [Scrum and XP from the
Trenches](http://wwwis.win.tue.nl/2R690/2019-2020_Q4/doc/ScrumAndXpFromTheTrenchesonline07-31.pdf)
- [Kanban](https://kanbantool.com/kanban-board)

## DevOps

- [DevOps README.md](https://github.com/chris-short/DevOps-README.md)
- The DevOps Handbook: How to Create World-Class Agility, Reliability, and Security in Technology Organizations

## Brain blow, fundamental

- Computer Networks: Principles, Technologies and Protocols for Network Design (by Olifer Viktor Grigorevich)
- Operating Systems: Design and Implementation (by Andrew S. Tanenbaum)

## K8s

https://github.com/slackhq/simple-kubernetes-webhook

## How to revert commit with secret. Example

```bash
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp 
$ git clone git@github.com:Luchik51/sa.it-academy.by.git 
Cloning into 'sa.it-academy.by'... 
remote: Enumerating objects: 30305, done.  
remote: Counting objects: 100% (185/185), done.  
remote: Compressing objects: 100% (116/116), done. 
remote: Total 30305 (delta 46), reused 158 (delta 34), pack-reused 30120 eceiving objects: 100% (30305/30305), 272.77 MiB | 2.99 MiB/s 
Receiving objects: 100% (30305/30305), 274.06 MiB | 3.95 MiB/s, done.  
Resolving deltas: 100% (9060/9060), done.  
 
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp 
$ cd sa.it-academy.by/ 
 
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp/sa.it-academy.by (master) 
$ git checkout md-sa2-21-22  
starting fsmonitor-daemon in 'C:/Users/XXXX/AppData/Local/Temp/1/sa.it-academy.by'  
Switched to a new branch 'md-sa2-21-22'  
Branch 'md-sa2-21-22' set up to track remote branch 'md-sa2-21-22' from 'origin'.  
 
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp/sa.it-academy.by (md-sa2-21-22) 
$ git log --oneline | less 
 
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp/sa.it-academy.by (md-sa2-21-22) 
$ git log --oneline -5  
28e5fb5e (HEAD -> md-sa2-21-22, origin/md-sa2-21-22) 11.K8s.Install  
3cc55c84 12.K8s.Deploy 
378b498b 10.k8s  
5b9a57d4 dos2unix all files  
2b4075e3 revert 8 and rewrite files  
 
### Save data outside repo 
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp/sa.it-academy.by (md-sa2-21-22) 
$ cp -r Andrei_Luchanok/11.k8s.install/ ../  

### Reset 1 commit which has secret data 
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp/sa.it-academy.by (md-sa2-21-22) 
$ git reset --hard HEAD~1  
HEAD is now at 3cc55c84 12.K8s.Deploy  
 
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp/sa.it-academy.by (md-sa2-21-22) 
$ ls -l Andrei_Luchanok/ 
total 12 
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:07 02.Git.local/  
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:07 03.Git.Local/  
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:07 05.Vagrant/  
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:07 08.Ansible.Workshop/ 
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:07 10.k8s/  
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:07 12.k8s.Deploy/ 
 

### Remove secrets 
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp/sa.it-academy.by (md-sa2-21-22) 
$ vim ../11.k8s.install/README.md  

### Move back clean files 
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp/sa.it-academy.by (md-sa2-21-22) 
$ mv ../11.k8s.install/ Andrei_Luchanok/ 
 
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp/sa.it-academy.by (md-sa2-21-22) 
$ ls -l Andrei_Luchanok/ 
total 16 
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:07 02.Git.local/  
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:07 03.Git.Local/  
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:07 05.Vagrant/  
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:07 08.Ansible.Workshop/ 
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:07 10.k8s/  
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:10 11.k8s.install/  <================== clean files
drwxr-xr-x 1 spishchyk 1049089 0 Aug 27 12:07 12.k8s.Deploy/ 
Prepare commit and force push:
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp/sa.it-academy.by (md-sa2-21-22) 
$ git add --all  
 
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp/sa.it-academy.by (md-sa2-21-22) 
$ git commit -m "Remove secret"  
[md-sa2-21-22 1d7fe78e] Remove secret  
 4 files changed, 65 insertions(+) 
 create mode 100644 Andrei_Luchanok/11.k8s.install/README.md 
 create mode 100644 Andrei_Luchanok/11.k8s.install/Vagrantfile 
 create mode 100644 Andrei_Luchanok/11.k8s.install/figures/k9s.png 
 create mode 100644 Andrei_Luchanok/11.k8s.install/figures/kubectl_context.png 
 
spishchyk@NLL000CQ3JPH2 MINGW64 /tmp/sa.it-academy.by (md-sa2-21-22) 
$ git push origin -f 

```


to be continued...
