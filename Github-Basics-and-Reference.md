## Foreword
Note that git and github.com are different things, and changes you make locally are not automatically reflected on github.com. For example, any branch create/destroy you do locally isn’t reflected on github unless you do a push. Any changes you make locally aren’t reflected in the github until you commit them locally, then push to remote. Merging a branch locally doesn’t change anything on github’s end. **Never ever ever push to main on github. That means never do work in the main branch locally, or push from the main branch**.

If you accidentally make some changes locally on the main branch, create a new branch from that point onward and continue any changes you make there. Then push that branch to github once you’re ready for those changes to be put into the project over all.

## Commands to know
**Before starting ANY work**:
`git pull`

After adding any changes to your files, and you want those changes to be tracked locally:

`git status`

`git add (files)`
– or –
`git add .`

`git add .` adds every file you changed to be tracked. IF you don’t want that, use the file names individually.

To commit your changes to the local branch (recording your changes in history):
`git commit`

This command will open an editor for you to write your commit messages. Make sure your commit messages are in the following format:
![image](https://user-images.githubusercontent.com/97236156/220478051-8c8c9703-5445-4079-b228-d8952fe5645c.png)

If you get an error complaining about not having a default editor set up, follow the instructions in that error to set one up. Personally I use neovim, but you can use whatever editor works for you. I'm pretty sure the editor can also be a GUI editor -- it doesn't have to be a terminal-based on but I've never done it that ways, so I probably can't be much help there.

To Create a new branch:
`git checkout -b new-branch`

To delete a branch:
`git branch -d branch_name`

To checkout a branch that already exists:
`git checkout branch`

To merge a local branch to another local branch:
`git merge branch_name`

If you want to see what the changes made between the last commit and what you've done:
`git diff` will show the differences in all files.

You can also run `git diff (file)` to show differences between what you've done currently and what the contents were in the most recent commit for a specific file. This command is really powerful and you should see `man git diff` for all its options.

If, on your local branch you mess something up and want to go back to how it was before you did anything, you can do various things depending on the stage you’re at.

If you haven’t done `git add` yet, and you only want to get rid of changes in a few files:
`git restore (file)`

If you haven’t done `git add` yet, and you want to undo every change you made:
`git reset --hard`

If you’ve already added, but not committed:
`git restore --staged (file)`

If you’ve already committed:
`git revert (Commit)`

Note that git revert will add a commit to the log showing that you undid a commit.

## Recommended Project Workflow
I personally prefer commits to be smaller and focused, with lots of commits happening. Ideally, I try to have my commits record individual tasks that were completed. For example, if I had to open a file, parse the contents, then do something with the content, each one of those things would end up being its own commit. "Parse contents" and "Do something with content" might even be their own sub-branches, each with their own commits. That depends on how much work is going on for each of the parts. Below is an example of how to do this kind of thing.
Let’s say you’re working on something called Task1. Part of the way through, you realize you have a large subtask that needs to be done before you can finish working on Task1. I would do the following in that situation:
* `git pull`
* `git checkout -b task1`
* (work on code …)
* `git checkout -b subtask`
* * (work on code, finishing the subtask)
* * `git add (changed files)`
* * `git commit`
* `git checkout task1`
* `git merge subtask`
* (more work on task1 code)
* `git status`
* `git add (files)`
* `git commit`
* `git push`
From here, go on Github and make a merge request for your changes into Main.

After your changes are pulled into the Main branch on the remote repository on Github, you can either delete your working branch on your local machine and git pull from main, or you can merge your local work into main and git pull. Both should result in the same thing happening.
