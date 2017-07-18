GitHub EGit master rejected non fast forward (Conflicts b/w local and master branches)

« pull request from the master if any conflicts resolve them.

[Example](https://stackoverflow.com/a/38737431/5081877) [`Egit Finding,Edit conflicting files`](https://help.eclipse.org/neon/index.jsp?topic=%2Forg.eclipse.egit.doc%2Fhelp%2FEGit%2FUser_Guide%2FTasks.html#Finding_conflicting_files) and Committing a merge

```
commit a9ec9c1aebed3ffe91374534d108482babd4c811
Author: yashwanth.m <yashwanth.m@Development-45.infotreesolutions.com> 2017-07-18 12:26:50
Committer: yashwanth.m <yashwanth.m@Development-45.infotreesolutions.com> 2017-07-18 12:26:50
Parent: 8e376b9432445308d70622f1f63a8355a65272ea (Initial Commit)
Branches: master
	
	diff --git a/src/main/java/com/github/service/MailDomain.java b/src/main/java/com/github/service/MailDomain.java
index 8268afe..8a14f9c 100644
--- a/src/main/java/com/github/service/MailDomain.java
+++ b/src/main/java/com/github/service/MailDomain.java
@@ -2,7 +2,7 @@

<<<<<<< HEAD {{ local reop data }} ======= {{ master repo data }} >>>>>>> branch 'master'
```

![Conflicts EGIT PULL](https://help.eclipse.org/neon/topic/org.eclipse.egit.doc/help/EGit/User_Guide/images/Egit-0.10-merge-conflict.png)

1. Using Merge Tool
	RC - Team merge
	![MergeTool Conflicts](https://raw.githubusercontent.com/Yash-777/AngularSpringProject/master/WebContent/images/wiki/MergeTool%20Conflicts.png)
	
2. Form `Synchronised` View 
	- Select the File which has conflicting
		« R.C On it and then select and click on [**`Mark as Merged`**]
3. Form `Git Staging` view commit the changes.
	Then click Commit in order to commit the conflict resolution.
	
	![StagingViewConflictsResolved](https://help.eclipse.org/neon/topic/org.eclipse.egit.doc/help/EGit/User_Guide/images/Egit-3.1-StagingViewConflictsResolved.png)
	
	« push the rpository
	![Conflicts Between Users](https://raw.githubusercontent.com/Yash-777/AngularSpringProject/master/WebContent/images/wiki/ConflictsBetweenUsers.png)