SciRate may be down during this weekend (in GMT+0 time) for a (much-needed) upgrade! There shouldn't be anything visibly different; it's almost all behind the scenes.

After we come back, please keep an eye out for anything not working right, and please file an issue if you see something that needs fixing!

Thanks for your patience.

---

Upgrade beginning (Sat Jun-02 2021)

Steps

- [x] Take site offline
- [x] Backup database
- [x] Test restored DB locally
- [x] Locally run the `es:migrate` task, _and time it_ ( 30 minutes )
- [x] Check server disk space
- [x] Upgrade ruby on the server
- [x] Install newer elasticsearch
- [x] Install new version of Ubuntu !! (because elasticsearch didn't install)
- [x] (optional) Backup old elasticsearch data
- [x] Uninstall old elasticsearch
- [x] Deploy
- [x] Run live migrate
- [x] Make site live again
- [x] Test things
- [x] Close PR
- [x] Put up note pointing to github
- [x] Relax


Notes:
 - I hate rails.
 - The production environment is quite different to the dev environment, and many things didn't work.
 - ~I'm trying to debug the assets at the moment.~

Interesting issues:
 - Font awesome change it's name to Font-Not-Awesome
 - Rails file loading is a mystery (in order for rake tasks to run I need them in `./lib/tasks`, but this means I have to copy from rb files into `./lib` when someone else said, if I want them to be imported, they need to be in `./app/lib`)
 - `strace rails c` shows that ruby loads files from all gems first, which is a hilarious issue
 - I used `git bisect` and it was kind of fun; @JacksonBates used it to find the FontAwesome issue
 - SciRate is Haunted

