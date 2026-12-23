IcePick Build Log

02/12/2026
Tool Versions:
gcc (Ubuntu) version 15.2.0
git version 2.53.0
gh (github) version 2.46.0
cmake version 4.2.3
Yosys version 0.71+164
Next Generation Place and Route (Version nextpnr-0.11.1-144-g2b232794)
Icarus Verilog Parser/Elaborator version 14.0
openFPGALoader version 1.2.0

Had a typo when creating hdl, pcb, and doc folder, instead creating a folder called pcb.doc. Fixed by deleting folder and reinitialzing.


23/12/2026 - First commits, drafting spec as a prediction 
Learning Git Fundamentals (Staging Area, Commits)

What does "git commit -m" do, and what does plain "git commit" open?
1. "git commit" commits the tracked files in the staging area to the current working branch, while "git commit -m" does the same function but lets the user append the commit message inline with the commit command.

What does the output of a commit report about the snapshot it wrote?
2. The output of a commit report tells the user what files in the staging area were pushed to the branch, and what occurred for those files: whether files were added, modified, deleted, or changed in any way.

What does "git commit -a -m" stage for you, and which files does it skip?
3. "git commit -a -m" performs the same function as the "git commit -m" command, however it removes the step requiring the user to add files into the staging area with "git add". Using "-a" will stage and commit every tracked file that was changed in some way, and ignore all files specified with ".gitignore". 
