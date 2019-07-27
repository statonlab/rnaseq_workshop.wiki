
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
  * [Website](https://github.com/relipmoc/skewer)
  * [Paper](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-15-182)
* **Trimmomatic**
  * [Website](http://www.usadellab.org/cms/?page=trimmomatic)
  * [Paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4103590/)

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

