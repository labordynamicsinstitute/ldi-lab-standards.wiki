# Use of LaTeX
We use LaTeX preferably for writing articles. This may be directly, editing a LaTeX document, or using Sweave within Rstudio.
## Tools
- Online: [Overleaf](https://www.overleaf.com/) (see below). If needed LDI will pay for a student subscription, check with us. 
- Offline: [TeXstudio](https://www.texstudio.org/) + Tex distribution will work for all systems (Linux: [texlive](https://www.tug.org/texlive/), Windows: [texlive](https://www.tug.org/texlive/windows.html) or [Miktex](https://miktex.org/), Mac: [MacTeX](https://www.tug.org/mactex/)). 
- Git and Github. 
> Never write a document that is not synced with Github. This is true for both Overleaf and TeXstudio. The same document can be edited in Overleaf and TeXstudio

# Overleaf V2
If you do not see an option to "Sync to Github", please let us know, so we can purchase a subscription. Those using Overleaf prior to Summer 2018 are probably grandfathered into that option without paying, so do check.

# Github and Overleaf
Our standard procedure is to use Github in conjunction with Overleaf
- It does not matter where you start 
  - create a repo on Github, then clone it from Overleaf
  - create a Overleaf document, then push it to Github
- You MUST consider Overleaf as if it were your second (or third or fourth) computer
  - it does NOT continuously sync with Github
  - you must check against Github before working to see if there are changes on Github that Overleaf does not yet include (.e.g, because other members of your team worked directly on Github, or on their desktops)
  - you must `push` your Overleaf changes to Github before finishing work

## Syncing
### Open the Overleaf menu
![menu](https://raw.githubusercontent.com/labordynamicsinstitute/ldi-lab-standards/6597812917741075be6ae663ba7cbd580660071a/media/overleaf-pic1.png)
### Choose Github option
![github option](https://raw.githubusercontent.com/labordynamicsinstitute/ldi-lab-standards/6597812917741075be6ae663ba7cbd580660071a/media/overleaf-pic2.png)
### Push/Pull to Github
You may not always have something to pull, but Overleaf will tell you. When pushing, add an informative message!
![github push](https://raw.githubusercontent.com/labordynamicsinstitute/ldi-lab-standards/6597812917741075be6ae663ba7cbd580660071a/media/overleaf-pic3.png)

> Note that the pushed content will be tagged as belonging to the person who first created the Overleaf document!

# Offline  document editing
Because the primary location of the document is on Github, you can  clone the repo and edit the document on your desktop using TeXstudio. 

# Bibliography and LaTeX
We strongly suggest using a Bibtex (possibly Biblatex) based bibliography. 

## Tools
- [Zotero](https://www.zotero.org/) - convenient for collecting references
- [Jabref](http://www.jabref.org/) - cleaner bibtex

## Procedures
- Write the bib file to your document repository, or refer to a common bib library shared across projects
- Bib(La)TeX can reference multiple databases
- Biblatex ([cheatsheet](http://tug.ctan.org/info/biblatex-cheatsheet/biblatex-cheatsheet.pdf))
  - can use remote libraries (caution: somewhat iffy on Overleaf)
  - allows for more fine-grained control over citations
  - uses the more modern and commonly used  CSL library for layout of references, but is not compliant with all journals
- For Overleaf + Zotero:
  - make the group or collection public
  - on Overleaf, upload a URL-based file (which will store it as a link) to the Zotero API. The URL will look like this:
```
https://api.zotero.org/groups/2249725/items?format=biblatex
```
  - save it as something like `zotero-(GROUP).bib`
  - you can keep this link updated by running Zotero sync from your Zotero client, and refreshing the link in Overleaf