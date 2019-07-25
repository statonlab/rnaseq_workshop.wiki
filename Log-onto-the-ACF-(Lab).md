
Log in to ACF:

   `   ssh yourusername@duo.acf.tennessee.edu`

[[Create a handy shortcut for logging in so you don't have to type as much]]

---

Qsub to the Debug Queue (the third version!):

`qsub -I -A ACF-UTK0085 -q debug -l walltime=1:00:00,nodes=1:ppn=1,naccesspolicy=singleaccount`

---

After qsub, if you have problems with line wrappings, try

`resize`

---

Class directory on ACF:

`/lustre/haven/courses/EPP622-2018Fa`

---

Your folder in the class directory on ACF:

`/lustre/haven/courses/EPP622-2018Fa/yourusername`