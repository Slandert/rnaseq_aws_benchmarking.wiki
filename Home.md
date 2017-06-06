## Preamble

An explosion of new tools in the RNA-seq space has necessitated establishing ways to benchmark their performance with different datasets and parameters.  Though some of these tools require computing power far beyond what common desktop computers can provide, the advent and falling price of cloud computing resources has made it possible to perform such analyses from anywhere at a nominal cost to the user.

Obi Griffith has provided an excellent resource into the use of AWS: setting up an account, launching an instance, and applying it to common steps in RNA-seq pipelines: https://github.com/griffithlab/rnaseq_tutorial/wiki/Intro-to-AWS-Cloud-Computing

This tutorial is a roadmap to launching a simple benchmarking instance that can be used to compare performance of novel alignment tools with established ones on an established, synthetic dataset.

# Table of Contents
##    1.  [Introduction and Resources](https://github.com/Slandert/rnaseq_aws_benchmarking/wiki/Introduction-and-Resources)
##    2.  Preparing an EC2 Instance
        i.  Launching the Instance
[Reference Genome](https://github.com/Slandert/rnaseq_aws_benchmarking/wiki/Reference-Genome-and-Annotation)  
[Data for Benchmarking](https://github.com/Slandert/rnaseq_aws_benchmarking/wiki/Data-for-Benchmarking)  
[Common Alignment Tools](https://github.com/Slandert/rnaseq_aws_benchmarking/wiki/Common-Alignment-Tools)  
   ## 3.  [Running the Alignment](https://github.com/Slandert/rnaseq_aws_benchmarking/wiki/Running-the-Alignment)
   ## 4.  [Comparing the Output](https://github.com/Slandert/rnaseq_aws_benchmarking/wiki/Comparing-the-Output)


## What you will need:

An AWS account

[An SSH client such as PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

[An FTP client such as WinSCP](https://winscp.net/eng/download.php) (optional but useful)

A credit card with enough money to buy a small coffee