Hi all,

I am writing this tutorial because THE WHOLE UPLOADING PROCESS IS KILLING ME!!!  
I hope my sacrifice could save everybody's time and efforts in the future. 
In this tutorial, I am going to show you how to upload large RNA-Seq data (>10GB) to `SRA` and create `Bioproject` and `BioSample` for the first time user. (Why also `Bioproject` and `BioSample`? That's because they are the prerequisite data to SRA.)  

## Intro

At this point, your question may be "WHY WOULD I HAVE TO UPLOAD MY DATA?"
The answer is simple: for publication. 
More and more journals are asking researchers to provide the original data upon submission. For example, here is the requirement for Scientific Reports under the [Sharing datasets](http://www.nature.com/srep/journal-policies/editorial-policies#availability) section:
> Datasets must be made freely available to readers from the date of publication, and must be provided to Editorial Board Members and referees at submission, for the purposes of evaluating the manuscript.  

If you are worried about credential issues, you can set up a time to make your data public accessible (up to 4 years later) or upon publication, depends on whichever comes first. [The SRA can help to generate a link for reviewers without publishing making your data](https://www.ncbi.nlm.nih.gov/sra/docs/submitquestions/#question9sp).

## Initial steps

Google "NCBI SRA", this is what you'll find:
![](https://s15.postimg.org/eslch20vf/Screen_Shot_2017_03_10_at_10_01_56_AM.png)

Once you click on "how to submit", you will be lead to [SRA Submission Quick Start](https://www.ncbi.nlm.nih.gov/sra/docs/submit/)

If you look closely, I know you probably won't, but if you look closely, you will notice this line **"You can complete both your BioProject as well as BioSample submissions within SRA wizard in Submission Portal."** I am not lying to you. It's written here:
![](https://s28.postimg.org/f6hpu3gfx/Screen_Shot_2017_03_10_at_10_11_38_AM.png).  

However, if you are naive enough to follow their rule, then you are wrong. You will be stuck at a later step FOREVER, just like what happened to me. So, ignore the tempting sentence and start from `BioProject` as the following instructions:  
![](https://s23.postimg.org/5w5k3d10b/Screen_Shot_2017_03_10_at_10_15_57_AM.png)

## BioProject  

Go to the [Submission portal](https://submit.ncbi.nlm.nih.gov/)
Click on `BioProject`  
Click on `New submission`  
Step 1 Submitter: There shouldn't be any problem, just ask yourself who you are. 
Step 2 Project Type: My `Project data type` is "Transcriptome or Gene expression" and my `Sample scope` is "Multiisolate" because I am comparing multiple individuals within the same species. 
Step 3 Target: The only required slot is `organism name`.
Step 4 General Info: You will be asked to select a publication date. It could be immediate or as far as 4 years later or upon publication. Then you will have to put as project title and description.  
Step 5 BioSample: Here's the fun part! If you are like me, the first time user, you will have to click on `register at BioSample` first then come back to this page later. 
![](https://s14.postimg.org/kx82uba4h/Screen_Shot_2017_03_10_at_10_34_03_AM.png)

## BioSample  

