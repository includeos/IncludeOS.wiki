# Contributing to IncludeOS

Feel free to [clone, edit and send pull-request](https://help.github.com/articles/using-pull-requests).

* Send any and all pull-requests to the [dev-branch](https://github.com/hioa-cs/IncludeOS/tree/dev). It's ok if it comes from your master branch.
1. Do "one thing" pr. pull-request. This makes it possible to quickly see and understand what you've done.
2. Everything you commit will be under the same license as this repo and the copyright holders will retain the right to publish your commits under a different license.
3. State what you have done in the commit message. Avoid general terms like "minor changes". Commit messages should also be short so pt. 1 is important.
4. Avoid lots of reformatting and program changes in the same commit. If you're making drastic changes to a file, but mostly adding comments, reformatting, cleaning up etc., please do this in a separate commit and mark it as *reformatting*/*documentatation*. Otherwise github will light up the whole file and people that mostly / only care about the actual program changes will have a hard time finding them.
5. Please don't redo the folder-structure - if you have suggestions for this, just post an issue explaining the benefits of your suggested structure.

### Consider making a standalone module!
We're working on a github-based package manager, much like [npm](https://www.npmjs.com/). Most new functionality from us, such as HTTP and a REST-framework, will probably come out like separate packages - each with their own repository. This will help keep the IncludeOS core small, and easier to maintain. Clearly, we also want to gather everything in one place, and our upcoming package manager will be doing that. Meanwhile: If you do want make a module - just make it a separate github-repo, and let us know about it. We'll link to it from here, until the package manager is ready.

## Issue tracker
Post any issues not already mentioned, in the [issue tracker](https://github.com/hioa-cs/IncludeOS/issues). You can also post questions, not answered in the [FAQ](https://github.com/hioa-cs/IncludeOS/wiki/FAQ).