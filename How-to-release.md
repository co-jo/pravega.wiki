If you are releasing a version of Pravega, then you must read and follow the instructions. The steps here are based on the experience we are building across releases, so if you see any point that requires changes or more detail, feel free to raise it or modify the document.

# Preparing the branch

Preparing the branch consists of making any necessary changes to the branch you will be working on as part of releasing. There are two possible situations:

* Bug-fix release: This is a minor release version over an existing release branch
* Feature release or non-backward-compatible release: This is a change to either the first or the middle digit, and it requires a new release branch.

## Bug-fix release

If this is a bug-fix release, then there is no need to create a new branch. First identify the branch you'll be working on. It will be named `rx.y`, e.g., `r0.2`. The preparation consists of:
1. Changing `pravegaVersion` in `gradle.properties` from `x.y.z-SNAPSHOT` to `x.y.z`. For example, if the current value is `pravegaVersion=0.2.1-SNAPSHOT`, then change it to `pravegaVersion=0.2.1`.
2. Merge this change
3. Tag the commit with `vx.y.z-rc0`. For example, `v0.2.1-rc0`.

A couple of observations about step 3:
1. There are two ways to tag:
  a. *Via the command line*:
```
   > git checkout rx.y
   > git tag vx.y.z-rc0
   > git push upstream vx.y.z-rc0
```
  Make sure you have your `upstream` set up correctly

  b. *Via GitHub releases*: when creating a release candidate, GitHub automatically creates the tag for you in the case one does not exist yet. We will take more about release candidates in a minute.
2. It is possible that a release candidate is problematic and we need to do a new release candidate. In this case, we need to repeat this tagging step as many times as needed. Note that when creating a new release candidate tag, we do not need to update the pravega version.

## Major release

A major release changes either the middle or the most significant digit. In this case, you do need to create a new branch. The process is the following, assuming for the sake of example that the new release is `0.3.0`:

```
  > git checkout master
  > git tag branch-0.3
  > git push upstream branch-0.3
  > git checkout -b r0.3
  > git push 
``` 

