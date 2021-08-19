## Preparation

Clone the wiki alongside the main project repository:

```
git clone git@github.com:gleb812/pch2csd.wiki.git
```

So that:

```
$ pwd
/d/projects

$ ls | grep pch2csd
pch2csd
pch2csd.wiki
```

## Building and uploading the status page

Generate the status page, move it into the wiki repository, add, commit and push:

```
$ cd pch2csd
$ python -m pch2csd.app gen_udo_status_doc
$ mv Module-implementation-status.md ../pch2csd.wiki/
$ cd ../pch2csd.wiki/
$ git add . && git commit -m 'update udo_status_doc'
$ git push
```