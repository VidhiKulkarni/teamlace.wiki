1.ubuntu@ip-172-31-4-121:~$ cd teamlace/

The next line in the console should read: ubuntu@ip-172-31-4-121:~/teamlace$

stash any changes you may have on ubuntu: ubuntu@ip-172-31-4-121:~/teamlace$ git stash

pull from github: ubuntu@ip-172-31-4-121:~/teamlace$ git pull

ubuntu@ip-172-31-4-121:~/teamlace$ source teamlace/bin/activate

The next line in the console should read: (homesite) ubuntu@ip-172-31-4-121:~/teamlace$

(homesite) ubuntu@ip-172-31-4-121:~/teamlace$ pip install -r requirements.txt

(homesite) ubuntu@ip-172-31-4-121:~/teamlace$ sudo systemctl restart teamlace.service

(homesite) ubuntu@ip-172-31-4-121:~/teamlace$