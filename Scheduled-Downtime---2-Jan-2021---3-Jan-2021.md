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
- [ ] Upgrade ruby on the server
- [x] Install newer elasticsearch
- [ ] Install new version of Ubuntu !! (because elasticsearch didn't install)
- [x] (optional) Backup old elasticsearch data
- [ ] Uninstall old elasticsearch
- [ ] Deploy
- [ ] Make site live again
- [ ] Test things
- [ ] Close PR
- [ ] Relax
