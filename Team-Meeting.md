# Team Meeting Agenda
* Team Status/Tasks
  * Avionics
    - Z Card installed, camera demonstrated working
    - Lens installed (?)
  * Comms
    - satcomm configuration settled(?).  Need to check in to irvine-01-cfg project.
  * Power
    - DSA deployment script
  * Prime
    - uvccapture testing
    - star tracker testing
  * Propulsion
    - EDU/SPI interface testing
* Development Topic - git development
  * Basic work flow
    1. (first time only) git clone [URL to git project]
    2. Make your code changes (e.g. myfile.txt)
    3. Mark the files you want to commit.  This stages the files for commit.
       
       > git add myfile.txt

    4. Commit your files.  This commits your changes to your local repository

       > git commit -m "your commit message" myfile.txt

    5. Make your file available to other people by pushing it to github:

       > git push
    6. If other people have made changes, you will get an error from the
       push command.  You will need to pull the changes from github:

       > git pull
    7. If someone modified the same file, git will try to automatically
       merge it.  If someone modified the same line, you will need to merge it

       > git mergetool
    8. After the merge, push your changes to github:

       > git push       
  * Branch development
    * Why use branches?
     - Branches allow developers to commit/checkpoint their code without
        affecting the main stable branch (the master branch) until the code
        is stable enough to be integrated into the main build.
      - Branches allow code reviews to occur before the code makes it into the
        master branch.
    * Branch commands
      - Create a new branch and switch to it:

        > git checkout -b _branch name_
      - Switch to a branch

        > git checkout _branch name_
    * Standard branches

      | Branch Name | Purpose |
      |--- | --- |
      | master      | Main stable code |
      | dev         | Development code |

      Developers should only commit to the dev branch and user/temporary branches.
      Software lead will review the code and merge the code into the 
      master branch when it is ready.      
    * Other branches
      Other branches may be created (usually temporarily) to work on a feature
      or bug fix.  These branches should be made off of the dev branch and merged
      into the dev branch when the code is ready.  These branches may be pushed to github
      if multiple users are collaborating on a given feature
      

  * Exercise
    Create test branch, `initDeployment` and collaboratively 
    create the initial launchDeployment.sh script      

      
* Reference Links
  - [System States Overview](http://htmlpreview.github.io/?https://github.com/irvinecubesat/irvine-01-sw/blob/master/doc/output/SystemStates.html)
  - [Architecture](http://htmlpreview.github.io/?https://github.com/irvinecubesat/irvine-01-sw/blob/master/doc/output/SystemArchitecture.html)
  - [Task List](https://github.com/irvinecubesat/irvine-01-sw/blob/master/doc/irvine-01_tasks.org)
    