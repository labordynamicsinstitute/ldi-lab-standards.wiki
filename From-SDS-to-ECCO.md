# Introduction

SDS is a secure server with restricted access to the internet. It is mostly used to host confidential data. The researcher, after having run their analysis of the data, can transfer the product of this analysis to ECCO. In contrast to SDS, ECCO allows the researcher to access the web and synchronize their files using either version control systems - e.g. GitHub and subversion - or the browser. We recommend full attention to the confidentiality restrictions previously agreed upon to access the data in the first place.

# How to do it
Let's assume you have a folder named `/my-project-sds` at SDS. The following steps illustrate one way of transferring analysis output from the SDS folder to ECCO.

### Step 1: Create your folders at ECCO
We recommend the creation of two folders **at ECCO**. Let's name them `/my-project-mirror` and `my-project-out`. The first folder will be a copy of of your folder `/my-project-sds`.     