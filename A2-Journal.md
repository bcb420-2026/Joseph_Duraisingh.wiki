Here I am documenting the trials and tribulations that is my A2

Where I started from:
I brought in my limma output from A1 which importantly had adjusted pvalue (which I used to filter significant genes for any under 0.05) and T value for gsea. Logfc was of course important for ORA, and this was divided up into positive, negative and both sets based on that logfc.

Deciding on a tool to use:
I tried g:profiler and clusterprofiler for thresholded analysis and standard gsea, fgsea and clusterprofiler for the non-thresholded analysis. Ultimately all tools gave comparable outputs, but I valued being able to include as many steps as I could into the R Notebook, which is why I found the clusterprofiler package to be the most useful. Although the exact algorithms differed a bit, for the purpose of the analysis they were equivalent to use, just with different inputs and outputs. Being able to use the same package for both was very useful as well.

Switching gene sets:
I originally chose the clusterprofiler built in pathways database, but I decided that for the context of this course it made sense to use the Bader lab geneset. I chose the reference file that had the most depth but the least extra noise as recommended in the gsea tutorial. This gave solid results and I think this reference set choice was the correct one.

ORA Analysis:
For the ORA analysis, both g:profiler and clusterprofiler package and I ended up going with clusterprofiler for the consistency with the tool used for the gsea analysis. For the thresholded analysis I was deciding between using the logfc cutoff at 1 or 0. Both would show the gene pathways from positive (or negative) differentiated genes, but by choosing 1 I would only be getting the genes with high variation and with 0 I'd be getting a wide range of genes that potentially introduced a bit more noise into the set. My solution ended up being not to decide and do both. My thought was that both could provide valuable information so a comparison between the two was done (for both the positive and negative side of the thresholding).

Initial interpretation:
My first impression seeing all of these different pathways was being a bit overwhelmed. Although there were some repeating themes, looking at the hundreds of different ones made it hard to draw conclusions. By reporting the top 12 significant pathways, it was much easier to start seeing some connections. For example, the positive ORA hits had several 'protein synthesis' pathways as the top hits which was a bit strange. And then a lot of other pathways like cell adhesion was down regulated and movement related pathways too. Overall I could see some connections but it still felt a bit vague at this point.

GSEA:
This step I tried figuring out a few different methods. I tried the official gsea app, but not only was it a bit fiddly to get the right files, but it didn't directly integrate into the notebook which I didn't like. FGSEA and Clusterprofiler were the two other methods in contention, and I decided to go with clusterprofiler, because there didn't seem to be much difference but I liked the consistency of using the same package for both the thresholded and non thresholded enrichment analysis. Used the limma t-value as the ranking metric as it is approximately a very standard gsea metric. Overall ran pretty well.


Initial interpretation:
There was notable overlap between the gsea results and the ora results. Fewer pathways came out as significant for the gsea which made it feel like a more reliable set of genes to use for system interpretations (on top of the fact that gsea is a less arbitrary measurement). Still a lot of pathways that seemed to differ quite a bit... 


Cytoscape troubles:
Getting cytoscape to work for this set of pathways was quite annoying for some reason. Since there were still a lot of significant pathways being represented, putting all of them into cytoscape was a hot mess so I chose to omit that from my analysis even though there probably were some interesting networks being created. I therefore subset it to just the strongest pathways (abs(NES) > 2) to cut down the more noisy pathways. And that created a much more manageable cytoscape network as shown.


Initial interpretations:
This is the point I still reached in reasonable normal time. I knew which pathways were activated because I had the data, and the simple enrichment map cytoscape graphs. As presented in my presentation, this was mostly Golgi transportation mechanisms, hedgehog pathways and a few other processes that suggested the involvement of internal processes being affected. Since I assumed this was all pathways I treated it more as 'changes to these pathways' over either positive or negative correlation.


Cytoscape better results:
Something didn't feel quite right about the cytoscape results so I spent a lot of time figuring out how to accurately capturing all if not as many of the significant pathways as I could. What I found out was that for some reason only the negative genes were making it onto the enrichment map which is quite problematic when not intentionally done!
When I tried to filter for the positive gene sets to create a juxtaposing graph, it refused to register them "No nodes connections detected" or equivalent. This took many hours of debugging, and eventually figured out a trick that involved multiplying all of the NES numbers negative, which then allowed for the enrichment map program to successfully display the new negative values properly. This was probably due to an internal filtering parameter gone rogue, but was very confusing to navigate. I had originally assumed it was capturing all of the pathways but after finding out the truth I was able to bring it around and do a more full gsea annotation analysis with the full picture.
As a result I got both my positive and negative enrichment maps with the positive one showing a lot of changes in protein production pathways while the negative one remained unchanged from before with the transportation and hedgehog genes.


Interpretations + literature review:
This part was by far the most time consuming and frankly where I got stuck on for an unreasonable amount of time. After generating the pathway hits, I wanted to have a clean thorough interpretation of the data. However, since there were so many pathways activated, it was hard to make a cohesive story for what the results were showing. I had to go through many iterations of this to get the right level of analysis that I felt comfortable submitting.
Using a comprehensive search involving keywords like: chronic stress + cortisol + "query pathway term", I could find connections for what was showing up in my data to actual literature. This is also the point where instead of just looking at these as cells under stress I looked into it more as fibroblasts under stress. This helped explain some of the pathways that were being expressed, as it represented to what degree the cells were performing their fibroblast duties such as wound repair and extracellular remodeling. Surprisingly good literature existed for expression patterns under cortisol treatment even in fibroblast cells. As such I was able to finally craft together a cohesive narrative to turn into the project submission.


Submission:
This assignment dragged on way longer than it should have... I also was having some trouble with merge conflicts since my code downloads a lot of files, so I created a new cloned folder and copied in all of the relevant files for submission.


Overall:
I found going through this process very valuable and it taught me some great skills of analyzing datasets and using analysis + literature to try to derive strong conclusions. At first the data seemed to complex and noisy to make sense from it, but through various analysis methods, trends started to emerge and a story could be built properly!

