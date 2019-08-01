First, we need to get the htseq files transferred over. Open a terminal and go to your Desktop. Create a folder called gene_counts and cd into it. Use scp to copy the htseq files over to your laptop.

```
scp mstaton1@duo.acf.tennessee.edu:/lustre/haven/courses/EPP531-2019Su/mstaton1/*counts.txt .
```

Here is the R code we'll be using. We'll be pasting this into R Studio.

First we need to set the working directory.

```
setwd("~/Desktop/gene_counts")
```

## install DESeq2 from bioconductor if you don't have the package.
```
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("DESeq2")
# Load DESeq2 package
library( "DESeq2" )
```

Our first goal is to build a dataframe in R that looks like this:
```
      sampleName  fileName                timepoint
1     10-400      10-400.counts.txt       400
2     10-800      10-800.counts.txt       800
3      8-400       8-400.counts.txt       400
4      8-800       8-800.counts.txt       800
5      9-400       9-400.counts.txt       400
6      9-800       9-800.counts.txt       800
```

The dataframe should always contain the sampleNames, the filenames, and a column for each factor in the experimental design. (These columns define the factors for the generalized linear model).

Our strategy is going to be to build a vector of elements for each column, then bind them together into a data frame. (You can think of a vector as a simple list).

First, let's get the filenames as a character vector. We can read them in from the folder.
```
fileName <- list.files(pattern = "*.txt")
fileName
```

Next we need to get sample names into a character vector. **It is very important that the sample names are in the same order as the file names in the fileName vector **.

```
sampleName <- c("10-400", "10-800", "8-400", "8-800", "9-400", "9-800")
```

Next, we will do the same for our timepoints, again making sure our rows are going to line up.
```
timepoint = c( "400", "800","400","800","400","800")
```

Next, we bind the vectors together to generate our data frame, containing sample information
```
mySampleTable <- data.frame(sampleName, fileName, timepoint)
mySampleTable
```

**Its important to make sure the factors have the correct data all the way across!**

Fortunately, DESeq comes with a method to use HTSeqCount output data. This one method reads in all the important information - the experimental design from our data frame, the counts from the files, and your GLM model - and creates a new large data object.

```
dds <- DESeqDataSetFromHTSeqCount(sampleTable = mySampleTable, design = ~timepoint)
```

Now, we can run DESeq function to identify differential expression genes.
```
dds = DESeq(dds)
```

Lets look at our data a little bit. One interesting way to view our samples is to use a PCA plot. To do this, we need to follow the DESeq2 manual, which recommends to log transform the raw counts then use plotPCA.

```
rld <- rlog(dds, blind = FALSE)
plotPCA(rld, intgroup = "timepoint")
```

What does this tell us about our experiment?

Next, we can use ggplot to make a more attractive graph.
```
pcaData <- plotPCA(rld, intgroup = "timepoint", returnData=TRUE)
percentVar <- round(100 * attr(pcaData, "percentVar"))
```

# Use ggplot to make a better looking graph
ggplot(subset(pcaData), aes(PC1, PC2, color=timepoint)) +
  geom_point(size=3) +
  xlab(paste0("PC1: ",percentVar[1],"% variance")) +
  ylab(paste0("PC2: ",percentVar[2],"% variance")) + 
  coord_fixed() +
  theme_classic(base_size = 14)

# Get DEGs
res <- results(dds, alpha = 0.05, lfcThreshold = 1)
summary(res)
res_sig.df <- as.data.frame(res[ which(res$padj < 0.05),])

## Add gene annotation info
# read annotation info file in
annotat <- read.csv("../Apricot/Ppersica_298_v2.1.annotation_info.txt", header = TRUE, comment.char = '', sep='\t')
# keep first row for each unique gene in locusName, removing transcript isoforms
annotat <- annotat[!duplicated(annotat[,2]),]
head(annotat)
# remove '.v2.1' in the gene name to match the locus name in the annotation file
rownames(res_sig.df) <- gsub('.v2.1','',rownames(res_sig.df))

# Merge annotation content to DEGs
res.anno <- merge(res_sig.df, annotat, by.x = "row.names", by.y = "locusName", all.x = TRUE, all.y = FALSE)
## write annotated results to table
write.table(res.anno, file="DEG_sig.txt", sep = "\t", row.names = F)


## CHALLENGE

Can you fix a possible problem with this code?

1. We left out a factor that might be important. Thinking about the experiment, can you figure out what it is?

2. Modify mySampleTable to include another column with values for this factor.

3. Rerun DESeq, this time using the new factor in your experimental design.

4. What is the difference in the total number of significant hits? Did the top 5 most significantly differentially expressed genes change?