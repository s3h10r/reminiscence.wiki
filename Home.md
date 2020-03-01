Motivation
----------

This is a fork of Reminiscence where (small) things are implemented / changed to personal needs.
master-branch == upstream/vanilla. Branch "vostok-flavour" is the stuff i am working on.  
The branch is called "vostok-flavour" because i am using a RPi as workstation at the moment. ;)

Pull-request to upstream are sent if things are working fine and may be usefull for others too - or for closing a bug.

some changes
------------
adds: 
* `docker-compose.development.yml`
    * mounts the current app sources into the web-container. this allows to do code-changes "live" -
      every code-change on the host is automatically reflected in the container's fs.
      so page-reload triggers changed code immediately. in any case of doubt: reboot the containers(s)
      (web,nginx) and the latest changes are up'n'running for sure without rebuild. :)

* webdebugger (wdb.server,wdb)

git notes 
---------

* https://stackoverflow.com/questions/7244321/how-do-i-update-a-github-forked-repository


TODOs
-----

[P] django-channels for async calls -> improves UI

[X] view/page: recently_added(lastn=10)

[ ] i feel lucky - pick 1-3 links randomly (rediscover your archive)

[P] django debug toolbar 

[P] docker-postgres fix 

[X] armv7l suppport 


