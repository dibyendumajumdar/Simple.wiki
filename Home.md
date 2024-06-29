## Notes

Example of syncing upstream branch

```
git remote add upstream https://github.com/SeaOfNodes/Simple.git
git fetch upstream
git checkout -b cc_bb upstream/cc_bb
git push origin cc_bb
```
