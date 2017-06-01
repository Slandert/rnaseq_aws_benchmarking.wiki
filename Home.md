## Preamble

An explosion of new tools in the RNA-seq space has necessitated establishing ways to benchmark their performance with different datasets and parameters.  Though some of these tools require computing power far beyond what common desktop computers can provide, the advent and falling cost of cloud computing resources has made it possible to perform such analyses from anywhere at a nominal cost.

Obi Griffith has provided an excellent resource into the use of AWS: setting up an account, launching an instance, and applying it to common steps in RNA-seq pipelines: https://github.com/griffithlab/rnaseq_tutorial/wiki/Intro-to-AWS-Cloud-Computing

This tutorial is a roadmap to launching a simple benchmarking instance that can be used to compare performance of novel alignment tools with established ones on a popular, synthetic dataset.

## What You Will Need:

-An AWS account

-An SSH client such as PuTTY: https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

-An FTP client such as WinSCP (optional but useful): https://winscp.net/eng/download.php