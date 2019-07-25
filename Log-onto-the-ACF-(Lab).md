
Log in to ACF:

   `   ssh yourusername@duo.acf.tennessee.edu`

[[Create a handy shortcut for logging in so you don't have to type as much]]

---
You have logged into a "login" node, which is **NOT TO BE USED FOR RUNNING BIG COMMANDS**. Generally, anything that takes only a few seconds is ok, anything longer needs to be done on a different server.  How do you know what computer you are on?

This is how you find out:
`uname -a`

If says "login" anywhere in the name (the name is the second thing returned, after 'Linux'), you are on a login node. We need to get access to a different server for this course, so we can run actual commands without interrupting others. To do this, request a job on a compute node:

---

Qsub to the Debug Queue:

`qsub -I -A ACF-UTK0085 -q debug -l walltime=1:00:00,nodes=1:ppn=1,naccesspolicy=singleaccount`


If it says "ready" you are now on a login node. Lets check:

`uname -a`

Now you should see a computer with a name like 'acf-bc008', without the word login.

---

Class directory on ACF:

`cd /lustre/haven/courses/EPP531-2019Su`

---

Create a directory for yourself within this folder:

`mkdir youruserid`

---

Change into that directory:

`cd youruserid`

---

Check to make sure you are in your directory by using the command for 'print working directory':

`pwd`

This should return:

`/lustre/haven/courses/EPP531-2019Su/youruserid`


