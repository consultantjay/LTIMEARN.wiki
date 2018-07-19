Table of Contents
1. Introduction into version control systems
2. Introduction into Git
3. The details of the commit objects
4. Commit references
5. Git tooling
6. Installation of the Git command line tooling
7. Git configuration
8. Configure files and directories to ignore
9. Exercise: Setting up Git via the command line
10. Exercise: Performing a local Git workflow via the command line
11. Remote repositories
12. Exercise: Working with a (local) remote repository
13. Using Branches
14. Using tags in Git
15. Using Tags
16. Comparing changes
17. Analyzing the commit history with git log
18. Viewing changes with git diff and git show
19. Using the Git blame command
20. Commit history of a repository or certain files
21. git shortlog for release announcements
22. Stashing changes in Git
23. Remove untracked files with git clean
24. Revert uncommitted changes in tracked files
25. Using Git reset
26. Resetting changes with git reset
27. Deleting changes in the working tree and staging area for tracked files
28. Retrieving files from the history
29. See which commit deleted a file
30. Revert commits
31. Resetting the working tree based on a commit
32. Recovering lost commits
33. Remote and local tracking branches
34. Updating your remote-tracking branches with git fetch
35. Merging
36. Rebasing branches
37. Editing history with the interactive rebase
38. Using the Git cherry-pick command
39. Solving merge conflicts
40. Keep a version of a file during a merge conflict
41. Exercise: Solving a conflict during a merge operation
42. Solving rebase conflicts
43. Handling a conflict during a rebase operation
44. Aborting a rebase operation
45. Picking theirs or ours for conflicting file
46. Define alias
47. Error search with git bisect
48. Rewriting commit history with git filter-branch
49. Working with patch files
50. Git commit and other hooks
51. Handling line endings on different platforms
52. Migrating from SVN
53. Frequently asked questions


***

# 1. Introduction into version control systems
-- 1.1. What is a version control system?
A version control system (VCS) allows you to track the history of a collection of files. It supports creating different versions of this collection. Each version captures a snapshot of the files at a certain point in time and the VCS allows you to switch between these versions. These versions are stored in a specific place, typically called a repository.

You may, for example, revert the collection of files to a state from 2 days ago. Or you may switch between versions of your files for experimental features. The process of creating different versions (snapshots) in the repository is depicted in the following graphic. Please note that this picture fits primarily to Git. Other version control systems like Concurrent Versions System (CVS) don’t create snapshots of the files but store file deltas.
 
VCS are typically used to track changes in text files. These text files can for example be source code for a programming language, HTML or configuration files. Of course, version control systems are not limited to text files, they can also handle other types of files. For example, you may use a VCS to track the different versions of a png file.

-- 1.2. Localized and centralized version control systems
A localized version control system keeps local copies of the files. This approach can be as simple as creating a manual copy of the relevant files.

A centralized version control system provides a server software component which stores and manages the different versions of the files. A developer can copy (checkout) a certain version from the central sever onto their individual computer.

Both approaches have the drawback that they have one single point of failure. In a localized version control systems it is the individual computer and in a centralized version control systems it is the server machine. Both system makes it also harder to work in parallel on different features.

-- 1.3. Distributed version control systems
In a distributed version control system each user has a complete local copy of a repository on his individual computer. The user can copy an existing repository. This copying process is typically called cloning and the resulting repository can be referred to as a clone.

Every clone contains the full history of the collection of files and a cloned repository has the same functionality as the original repository.

Every repository can exchange versions of the files with other repositories by transporting these changes. This is typically done via a repository running on a server which is, unlike the local machine of a developer, always online. Typically, there is a central server for keeping a repository but each cloned repository is a full copy of this repository. The decision which of the copies is considered to be the central server repository is pure convention.

 