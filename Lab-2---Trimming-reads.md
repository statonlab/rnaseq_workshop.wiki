
Trimming using skewer  
---

Author      |  Date
----------  |  ---------
Fang Liu    |  07/26/2019


## Any thoughts? 

* Why trimming? 
* How does trimming work? 
* Advantages and disadvantages?

## Available software

* **Skewer**
* **Trimmomatic**

## Let's use skewer to trim the raw reads (each run will take 5min, here we just run skewer on one sample as a demo)

1. Let's make a directory, named with 02_skewer

```
mkdir 02_skewer
```

2. Load the skewer software into your working environment

```
module load skewer
```

3. run skewer with one sample

```
skewer -x ../adapter.fa \

```

## For loop code if you are interested

```
```

