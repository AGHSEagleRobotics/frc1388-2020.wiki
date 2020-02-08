# Sections
- [Using TortoiseGit](using-tortoisegit)
- [Committing your code](committing-your-code)
- [Getting the latest from master](getting-the-latest-from-master)
- [Merging your changes into master](merging-your-changes-into-master)

# Using TortoiseGit
Any operation done with TortoiseGit needs to be done through Windows Explorer. You must be anywhere within the project folder (ie `frc1388-2020` or `frc1388-2020/src/main` or anything else under the project folder). Additionally, nearly all of the operations are accessed by right clicking on empty space within space in Windows Explorer.

An easy way to open the project in Windows Explorer is to right click on any file in VSCode and click `Reveal in Explorer`.

# Committing your code

1. SAVE YOUR CODE
1. Open the project in Windows Explorer
1. Ensure you are **not** on master (never commit to master without first asking a mentor for permission)
1. Right click on empty space in Windows Explorer
1. Click `Git Commit -> "<your branch>"`
1. Ensure all files you want to commit are selected
   - You may have to check the `Show Unversioned files` box to see your files
   - You can click the `All` button (doesn't look like a button) to select all changed files
1. Check `Set Author` and fill in your name and email
   - Example: `Scott Techau <scottbot95@gmail.com>`
1. Enter your commit message
   - First line should be a short sentence (<~50 characters)
   - If you to have more description, do a blank line, then continue typing to your heart's content
   - Example: 
   ```
   This is a short summary.

   This is a longer, more informative description of the change that was made
   and the implications it might have.
   ```
1. Click `Commit`

# Getting the latest from master

Periodically, you should get the latest changes from master included into your branch. If you do this regularly, you are practically guaranteed to avoid merge conflicts and the merge conflicts you do get will be relatively small and easy to fix.

1. Open the project in Windows Explorer
1. Switch to master branch (skip this step if you are already on master)
   1. Right click and under `TortoiseGit`, choose `Switch/Checkout`
   1. From the `Branch` drop-down, select `master` (do **not** select `remotes/origin/master`)
   1. Click `Ok`
1. Right click and choose the `Git Pull...` option
1. Do **not** modify any of the inputs (unless directed to by a mentor) and click `Ok`
1. Switch back to your branch (same instructions as above but choose your branch from the drop-down)
1. Right click and under `TortoiseGit`, choose `Merge`
1. From the Branch drop-down, choose `master`
1. Leave all the other fields unchanged (especially the `Merge Message` field) and click `Ok`
1. Right click and run `Git Push...`
1. Leave all fields untouched (unless directed otherwise by a mentor) and click `Ok`

# Merging your changes into master

When you have completed your work on a piece of code and have tested it enough to feel it is ready to go on the competition robot, you should merge it into the `master` branch.

1. Follow the instructions in [Getting the latest from master](getting-the-latest-from-master) to get the latest changes from master into your branch.
1. Switch to master branch (skip this step if you are already on master)
   1. Right click and under `TortoiseGit`, choose `Switch/Checkout`
   1. From the `Branch` drop-down, select `master` (do **not** select `remotes/origin/master`)
   1. Click `Ok`
1. Right click and choose `Git Pull...` (Note: do this again even if you just did this as part of [Getting the latest from master](getting-the-latest-from-master))
1. Right click and under `TortoiseGit`, choose `Merge...`
1. From the branch drop-down, select the branch you have been making your changes on.
1. Leave all the other fields unchanged (especially the `Merge Message` field) and click `Ok`
1. Right click and run `Git Push...`
1. Leave all fields untouched (unless directed otherwise by a mentor) and click `Ok`