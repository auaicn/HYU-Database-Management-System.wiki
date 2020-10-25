Last login: Sun Oct 25 22:59:14 on ttys001
apple@Apples-MacBook-Pro ~ % 
apple@Apples-MacBook-Pro ~ % ls
Applications		Documents		Movies			Pictures		algo			eclipse			macvim			무제.txt
CG			Downloads		Music			Public			apps			eclipse-workspace	os_project
Desktop			Library			OneDrive		VirtualBox VMs		cscope.files		git_practice		restore
apple@Apples-MacBook-Pro ~ % cd ~
apple@Apples-MacBook-Pro ~ % ls
Applications		Documents		Movies			Pictures		algo			eclipse			macvim			무제.txt
CG			Downloads		Music			Public			apps			eclipse-workspace	os_project
Desktop			Library			OneDrive		VirtualBox VMs		cscope.files		git_practice		restore
apple@Apples-MacBook-Pro ~ % cd restore 
apple@Apples-MacBook-Pro restore % ls
2017_CSE2010_2016024811	2017_ITE2038_2016024811	2017_ITE2039_2016024811	2020_CSE4020_2016024811	2020_ELE3021_2016024811	2020_ITE2031_2016024811	DBMS
apple@Apples-MacBook-Pro restore % cd 2017_ITE2038_2016024811 
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % ls
2017_ITE2038_2016024811			2017_ITE2038_2016024811.bfg-report	2017_ITE2038_2016024811.wiki
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % cd 2017_ITE2038_2016024811
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % ls
project_1	project_2	project_3	project_4	project_5
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % git remote
DBMS_github
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % git push DBMS_github master
Enumerating objects: 380, done.
Counting objects: 100% (380/380), done.
Delta compression using up to 8 threads
Compressing objects: 100% (218/218), done.
Writing objects: 100% (380/380), 9.55 MiB | 1.20 MiB/s, done.
Total 380 (delta 166), reused 281 (delta 113)
remote: Resolving deltas: 100% (166/166), done.
remote: 
remote: Create a pull request for 'master' on GitHub by visiting:
remote:      https://github.com/auaicn/DBMS/pull/new/master
remote: 
To https://github.com/auaicn/DBMS
 * [new branch]      master -> master
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % 
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % ls
project_1	project_2	project_3	project_4	project_5
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % git status
On branch master
nothing to commit, working tree clean
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % git add *
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % git status
On branch master
nothing to commit, working tree clean
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % git remote
DBMS_github
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % cd project_1 
apple@Apples-MacBook-Pro project_1 % git status
On branch master
nothing to commit, working tree clean
apple@Apples-MacBook-Pro project_1 % git ls -al
git: 'ls' is not a git command. See 'git --help'.

The most similar command is
	lfs
apple@Apples-MacBook-Pro project_1 % git log
commit 068aba58e3fb4c8804100106c3cd1463a680e798 (HEAD -> master, DBMS_github/master)
Author: 2016024811 <crorowslowpp@gmail.com>
Date:   Sun Oct 25 23:51:37 2020 +0900

    Large file included
    
    
    Former-commit-id: 075669d22c9b842964f7078e5423b3632e2d4f00

commit 172ad38d2e4252d83b98cc2dcf28eb2f7d75c611
Author: kyung_ho <=>
Date:   Thu Dec 21 23:59:38 2017 +0900

    last commit
    
    
    Former-commit-id: e203dd29d43cc1c14a940bb0d9a3c0c2070fe1af

commit 98b5abe929608b47e4902b2ae08bae472ef89366
Author: kyung_ho <=>
Date:   Thu Dec 21 23:51:38 2017 +0900

    remove clusted things
    
    
    Former-commit-id: f7c91d31ca51114cb655ea5c1a2cb7ed284829af

commit 1dadabea34ca489340510f718c5c6d266f1bca4a
Author: kyung_ho <=>
Date:   Thu Dec 21 23:51:06 2017 +0900

    interleave error but upload
    
    
    Former-commit-id: de8727867abc7316422a78621fa6d73c069eafc1

commit 55ca6eb3fd6b9b991f5f5ed61b1360e6f06bb9d4
Author: auaicn <crorowslowpp@gmail.com>
Date:   Thu Dec 21 22:12:08 2017 +0900

    maybe it can help make error
    
    Former-commit-id: 217e45a6ae6d8d7d88beabef077c7fa23f371394

commit 5a5fd5fec6c11b93cc2e69ef0d519fff3d2616ab
Author: kyung_ho <=>
Date:   Thu Dec 21 22:11:32 2017 +0900

    make error
    
    
    Former-commit-id: 5b4976adbe26b853d5b7f5d61d00de19f1755edc

commit 12413f9c30d45018e38e5823f352ef1256781b69
Author: auaicn <crorowslowpp@gmail.com>
Date:   Thu Dec 21 21:49:58 2017 +0900

    Update main.c
    
    Former-commit-id: 3ac7a8f8375ee9e7305c0d229454b63c5738c1c5

commit 8adfb1b6f424d330640e34288fa98472b03767cd
Author: auaicn <crorowslowpp@gmail.com>
Date:   Thu Dec 21 21:49:22 2017 +0900

    Update bpt.h
    
    Former-commit-id: 8caeac829f97227af086b2edc88f20dfc0957b68

commit 10457bac60c1d3ea106c33f01f60dc3401e007c2
Author: auaicn <crorowslowpp@gmail.com>
Date:   Thu Dec 21 21:48:28 2017 +0900

    bpt.c
apple@Apples-MacBook-Pro project_1 % 
apple@Apples-MacBook-Pro project_1 % 
apple@Apples-MacBook-Pro project_1 % clear

apple@Apples-MacBook-Pro project_1 % ls
project1.sql
apple@Apples-MacBook-Pro project_1 %      
apple@Apples-MacBook-Pro project_1 % ls
project1.sql
apple@Apples-MacBook-Pro project_1 % cd ..
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % ls
project_1	project_2	project_3	project_4	project_5
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % cd ..
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % ls
2017_ITE2038_2016024811			2017_ITE2038_2016024811.bfg-report	2017_ITE2038_2016024811.wiki
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811 % cd 2017_ITE2038_2016024811.wiki 
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811.wiki % ls
home.md		transaction.md
apple@Apples-MacBook-Pro 2017_ITE2038_2016024811.wiki % vim home.md 

























































This program is useful in sequential insertion process.<br>
Using small size input ( 2^10 ) buffer size has no problem above 16 <br>

middle size set. { x-axis : buffer size | y-axis : execution time ( min ) } <br>
![image](/uploads/6d28fb60230a21d4ccf05667a96a2728/image.png)


buffer size 20 ( it covers small size test)<br>
![image](/uploads/ecf6c88f4db000442159fdb65822f148/image.png)
Using middle size input ( 2^15 ) buffer size has to be more than 120 <br>
-x- later this problem will be solved.<br>
with different size of buffer,following graph shows performance of each case.<br>

buffer size 160 ( it covers large set test )<br>
![image](/uploads/2d6447d3c9a56f89ba368e754e9f18a3/image.png)

buffer size 300 (large set test took a long time. it would have been succeed) <br>
![image](/uploads/c4d08aa276efdf9dce1cdb42d7ee142b/image.png)

buffer size 320 ( large set test took a long time. it would have been succeed )<br>
![image](/uploads/3c910bd448329d512dbc3de36c3d94a8/image.png)

buffer size 4000 ( it shows higher-performance than any other in medium test, but not for large test than size-320)<br>
![image](/uploads/5b4c233c4053677a37d6f5981b1c1079/image.png) <br>
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
~                                                                                                                                                                                                                                             
"home.md" 24L, 1182C
