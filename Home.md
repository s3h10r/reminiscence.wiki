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
    * mounts the current app sources into the web-container. this allows to deploy code-changes "live" -
      reboot container(s) (web,nginx) and latest changes are up'n'running. :)



TODOs
-----

[P] django-channels for async calls -> improves UI

[P] view/page: recently_added(lastn=20)

[X] armv7l suppport 


