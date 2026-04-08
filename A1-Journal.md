Settling on a dataset:
The most difficult part and the reason this took so long. I found three really interesting datasets which each had their own issues (though I now realize may have been ok to use). Dataset 1 was a single cell dataset but the paper it came with wasn't free access which was a bit problematic. Dataset 2 was a bulk-seq dataset that had a really interesting design, but the signal was really weak and almost no differentially expressed genes showed up (so I looked for another). The third dataset I wanted something I knew would get a clean signal, but that had TOO many differentially expressed genes. If they are almost all differentially expressed then not much use analyzing the pathways.

I then found the dataset I would proceed to use, GSE210302. This dataset told an interesting story. The experimental design was that fibroblast cells were grown in a cortisol broth (as well as a control broth) to see how the cells would react to chronic stress. The signal of 'stress' is quite broad, and cortisol represents one of the ways it is signaled. This created a nice dataset with clearly defined DE pathways as well as a context that has broadly applicable relevance in a modern world where so many people are going through chronic stress.

Data was downloaded from geo -> had to play with the code to extract the exact table I was interested in. Some gpt assistance with the regex and methods.

Since I much prefer working in gene names (like a sane person) I used biomart to map the ensembl names onto gene names, though I was getting issues properly making them rownames so I had to do some mild data cleaning to get it to work properly. (Eliminating ones that didn't map, dealing with double mappings gracefully etc.)

I chose limma to be my analysis method of choice partly because I was familiar with it, but also because it is comfortable using already normalized data like my file. Once this was ready I applied a log-normalizing algorithm to the set and that sums up the cleaning part.

Outlier removal: mds plot showed cortisol samples and control samples clustering together which was good except for an outlier control sample. Since the purpose of the control is to provide a neutral expression background, this was deemed by me more harmful to the analysis to keep than remove. Resulting in 5 control and 6 treatment replicates.

Everything else was standard DE workflow, I used EBays for the computation, Volcano plot to visualize the genes and got a LOT of hits (4871 DE genes) with adj pvalue < 0.05, with 660 logfc > 1 and 552 logfc < -1. This was too many to track down specific genes but the biggest outlier has literature on it about stress pathways which was good.

Overall this assignment was quite straightforward, but the dataset issues as well as writeup tripped me up quite a bit.