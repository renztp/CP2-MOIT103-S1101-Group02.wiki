## What is Git?
Git is a software tool that runs locally on your own computer. Its main job is Version Control—which is just a fancy way of saying it tracks every single change you make to your files.

Imagine you are writing a book or a complex report. Instead of constantly saving new files like:
- `project_v1.txt`
- `project_v2_final.txt`
- `project_v3_REAL_final_copy.txt`
Git acts like a Time Machine. You keep just one file, and every time you hit a milestone, you tell Git to take a "snapshot" (called a commit). If you mess up your code tomorrow, you can instantly roll back the clock to exactly how it looked yesterday.


## What is Github?
GitHub is an online home for those snapshots. It is a cloud-based website where developers upload their Git projects.

Think of it as Google Drive or Dropbox, but specifically designed for programmers.

Because it's on the web, GitHub does two major things:
- **Backup**: If your laptop spills coffee and dies, your entire project and its history are safe in the cloud.
- **Collaboration**: It lets teams of programmers work on the exact same project at the same time without overwriting each other's work. It also acts like a social network where people share their code publicly for anyone to use or improve.


## Why Git & Github is important for collaboration
Imagine a team collaborating on a massive company presentation:
- **Without Git:** You pass a single PowerPoint file around via email. Person B edits slide 3 while Person C is also editing slide 3 on their laptop. Chaos ensues.
- **With Git & GitHub Branches:**
    1. The perfect presentation sits on GitHub (**Main**).
    2. You make a private copy of the presentation (**Branch**) to rewrite Chapter 2.
    3. When done, you submit it to your manager for approval (**Pull Request**).
    4. Your manager checks your edits, fixes a overlapping typo you and a colleague made (**Merge Conflict**), and approves it.
    5. Your changes are instantly updated in the master copy for the whole team (**Merge**).


## Branching
Instead of 5 developers working on a single main.java file and communicating whether developer 1 can push his/her code before developer 2, or waiting for developer 3's code before developer 4 can continue on his/her feature. Branching can help developers have their own "versions" of the "main" version and work on their features, then later on they can "merge" their version to the main(a.k.a final working version). This way they can work asynchronously, collaborate on features, keep track on changes and experiment on specific features that they don't want to live on the final working version.

There are common industry standards that developers follow on how they structure their branches, but here is the most common branching plan:
- The Main Branch: This is the clean, working version of the app or website that users see. You leave this completely alone so it doesn't break. This branch will only get updated for every new working feature from other branches.
- Your Feature Branch: If you want to add a new feature (like a "Dark Mode" button), you "branch off" the main code. You get a perfect replica of the project to experiment on.

With branching, If your new code completely breaks the app in your branch, it doesn't matter! The Main branch remains perfectly safe and functional.


## Merging (Bringing code changes together)
Once you've built and tested your feature in your own branch, You want to bring it back into the main branch. This process is called merging. 

Most of the time, Git is smart enough to smoothly blend your changes with the main project. However, if you and a teammate both edited the exact same line of code in the same file, Git gets confused and flags a **Merge Conflict**.

**Merge Conflict**: Git essentially raises its hand and says, "Hey, look. Person A changed this line to X, and Person B changed it to Y. I don't know which one is correct. Please look at this and pick the winner." Once you tell Git which line to keep, the merge is complete.


## Pull Requests (The Review Board on Github)
This is where **GitHub** comes into play for collaboration. In a professional team, you don't just merge your branch into the Main code whenever you feel like it. You need permission.

To do this, you open a **Pull Request (PR)** on GitHub.

A Pull Request is essentially a formal message to your team saying: "Hey everyone, I finished the Dark Mode feature on my branch. I request to pull my changes into the main project. Can someone review it?".

GitHub provides a clean visual interface for this:
- **Code Review:** Teammates can look at your lines of code, leave comments (e.g., _"Line 42 could be faster"_), and request changes.
- **Automated Testing:** Teams often set up robots on GitHub to automatically test the new code to ensure it doesn't introduce bugs.
- **The Big Green Button:** Once the team approves, someone clicks "Merge," and your feature officially becomes part of the main project.