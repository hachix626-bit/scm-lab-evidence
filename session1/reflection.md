Q1: Why is commit history useful in maintenance? Give one situation and refer to your commits.
Commit history acts like an audit trail that explains who made changes, when they occurred, and why a specific update was introduced during maintenance. 
For instance, if an unexpected bug appears in our codebase, I can run git log and inspect earlier commits—such as my initial setup commit or a recent feature tweak—to find the exact snapshot where the system was still functioning properly.
This makes root-cause analysis significantly faster because we can review the exact diff or cleanly roll back to a working state rather than guessing what caused the error.

Q2: Difference between Git and GitHub, using your two repos as examples.
Git is the local command-line version control engine installed on my computer that tracks changes and manages snapshots, whereas GitHub is a cloud-based hosting platform used for remote storage and team collaboration.
For example, the first repository I created using git init existed entirely on my local drive, allowing me to stage files and make commits completely offline.
In contrast, the second repository hosted on GitHub acted as the remote hub where those local commits were published so collaborators could view, backup, and review the project online.

Q3: Why use a branch and pull request instead of changing main? What risk does this reduce?
Developing on a dedicated branch isolates new features or bug fixes so that the main branch remains clean, stable, and ready to deploy at all times.
Creating a Pull Request (PR) then introduces a formal review checkpoint where teammates can comment on code quality, request adjustments, and verify tests before anything gets merged.
This process drastically reduces the risk of pushing broken builds, conflicting edits, or unverified bugs directly into the shared production code.

Q4: Which commands changed only your computer, and which changed GitHub?
Local commands like git init, git add, git commit, git branch, and git merge only modified the working tree and the .git directory on my own laptop without needing an internet connection.
On the other hand, running git push sent my local commit snapshots over the network to update the remote repository on GitHub directly.
While git clone and git pull also connect to GitHub to download data, git push is the primary command that actively writes and updates content on the GitHub server.

| Term | Your definition in one sentence |
| :--- | :--- |
| **Repository** | The .git is like a storage folder on our machine that holds the entire project history, files, and branches so we can work completely offline. |
| **Working tree (working directory)** | The actual project folder on our laptop where we open, edit, and write your code before telling Git to track it. |
| **Staging area (index)** | It’s like a prep zone where we can selectively pick and group only the exact file changes we want to include in our next save. |
| **Commit** | A permanent, timestamped snapshot of our staged files with a log message explaining what we have changed and why. |
| **Branch** | An isolated side-track of the project where you can build features or fix bugs safely without breaking the main codebase. |
| **Merge** | The command that takes commit from one branch and integrates them back into another line of development. |
| **Remote** | A shared version of the repository hosted online (just like GitHub) where whole team has access, syncs, and reviews their code. |
| **Push/Pull/Clone** | **Clone** downloads a whole project onto our PC, **Push** uploads our local commits to the cloud repository, and **Pull** brings in our teammate’s newest changes. |
