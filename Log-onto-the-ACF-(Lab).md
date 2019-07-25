
Log in to ACF:

   `   ssh yourusername@duo.acf.tennessee.edu`

[[Create a handy shortcut for logging in so you don't have to type as much]]

---

Qsub to the Debug Queue:

`qsub -I -A ACF-UTK0085 -q debug -l walltime=1:00:00,nodes=1:ppn=1,naccesspolicy=singleaccount`

---

After qsub, if you have problems with line wrappings, try

`resize`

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
