Below are several common questions. More will be added as similar issues arise in the [issues section](https://github.com/ytakemon/GRETA/issues).

About GRETA: 
* [Package citation](https://github.com/ytakemon/GRETA/wiki/Frequently-Asked-Questions#q-how-to-cite-this-package)
* [Determine zygosity](https://github.com/ytakemon/GRETA/wiki/Frequently-Asked-Questions#q-how-does-greta-determine-zygosity)
* [GINI, GINIR, GRETA?](https://github.com/ytakemon/GRETA/wiki/Frequently-Asked-Questions#q-wasnt-this-package-called-gini-or-ginir-why-the-name-change)

Accessing data:
* [Download other DepMap data versions](https://github.com/ytakemon/GRETA/wiki/Frequently-Asked-Questions#q-how-to-download-and-use-other-versions-of-depmap-data)

Interpreting results:
* [Interpret genetic screen results](https://github.com/ytakemon/GRETA/wiki/Frequently-Asked-Questions#q-how-to-interpret-the-genetic-screening-results-from-gi_screen)
* [Interpret essentiality network results](https://github.com/ytakemon/GRETA/wiki/Frequently-Asked-Questions#q-how-to-interpret-the-essentiality-network-results-from-coessential_map)

Specific applications:
* [Using the Singularity container](https://github.com/ytakemon/GRETA/wiki/Frequently-Asked-Questions#q-how-to-run-singularity)
* [Perform context-specific analyses](https://github.com/ytakemon/GRETA/wiki/Frequently-Asked-Questions#q-how-can-context-specific-genetic-screens-or-essentiality-network-analyses-be-performed)

***

# About GRETA: 
## Q: How to cite this package?
**A:** A manuscript is currently being prepared. This section will be updated upon publication. For now, please run citation("GRETA")` in R for full citation including the DOI ([10.5281/zenodo.6940757](https://doi.org/10.5281/zenodo.6940757)).

## Q: How does GRETA determine zygosity?
**A:** Coming soon...

## Q: Wasn't this package called GINI or GINIR? Why the name change?
**A:** Yes, this package used to be called GINI, then GINIR, and now GRETA. 

**TLDR version:** Some people (who matter) told me they didn't like the name, so I pivoted to make people happy. 

**Long version:** My Ph.D. committee member pointed out that GINI (Genetic Interaction Network Identifier) was an overused acronym, which was true (see [Gini coefficient](https://en.wikipedia.org/wiki/Gini_coefficient), [GINI impurity for decision trees](https://en.wikipedia.org/wiki/Decision_tree_learning#Gini_impurity), etc.)... As a result, I stuck an `R` behind the name, GINIR (Genetic Interaction Network IdentifieR), to give it an R-programming vibe, which my PI said sounded weird (He pronounced it 
"Guh-nerr"). So then I re-re-named the package to GRETA (Genetic inteRaction and EssenTiality mApper), and people generally seem to react positively to it. I am hoping that GRETA sticks! 

***

# Accessing data:

## Q: How to download and use other versions of DepMap data?
**A:** Currently, one DepMap version will be prepared and accessible on this GitHub page per year. Please download the following version using the code provided below:
```
# 20Q1
wget https://github.com/ytakemon/GRETA/raw/main/GRETA_DepMap_20Q1_data.tar.gz

# 21Q4
wget https://github.com/ytakemon/GRETA/raw/main/Additional_DepMap_data_versions/21Q4/GRETA_DepMap_21Q4_data.tar.gz

# 22Q2
wget https://github.com/ytakemon/GRETA/raw/main/Additional_DepMap_data_versions/22Q1/GRETA_DepMap_22Q2_data.tar.gz
```

***

# Interpreting results:
## Q: How to interpret the genetic screening results from `GI_screen()`?
**A:** Coming soon...


## Q: How to interpret the essentiality network results from `coessential_map()`?
**A:** Coming soon...

***

# Specific applications:
## Q: How to run Singularity?
**A:** For this you will need to install Singularity. Please refer to their [documentation](https://docs.sylabs.io/guides/3.5/user-guide/quick_start.html#quick-installation-steps).

Once Singularity is installed, follow these steps on your command line/terminal to interact with R sessions. 

```
# Pull GRETA container from Sylabs
$ singularity pull --arch amd64 library://ytakemon/greta/greta:0.4.1

# Open interactive container
# singularity shell greta_0.4.1.sif
```

Inside the container:
```
# Open pre-configured R
Singularity> R
```

Within R:
```
# DepMap data are pre-installed into the container and can be found here:
list.files("/home/GRETA/data/20Q1/data/")

# Necessary packages have already been installed, and thus can be loaded directly
library(GRETA)
library(tidyverse)
```

## Q: How can context-specific genetic screens or essentiality network analyses be performed?
**A:** Coming soon...


 