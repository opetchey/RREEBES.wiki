It may be useful to read data or code directly from a repository on the github website. For example, one does not then need to change working directories / paths in the R code. Reading (sourcing) R code direct from github may be convenient, but during development may not be so sensible, as any changes to this sourced code will need to be synced to the github website, before they are sourced.

### Reading a text (e.g., csv) file from github

On the getup website, navigate to the text file. E.g., [here](https://github.com/opetchey/RREEBES/blob/master/Beninca_etal_2008_Nature/data/nutrients_original.csv) is the web page for the nutrients data set of the Beninca et al (2008) reproduction. Find the button that says "Raw" and click on it. [Here](https://raw.githubusercontent.com/opetchey/RREEBES/master/Beninca_etal_2008_Nature/data/nutrients_original.csv) is what you see for the nutrients data. Its a raw text file. It is the URL of this web page that we give to R as the location of the data. So copy this URL. Then we insert the URL into the following R code:

`
require(RCurl)

nuts <- read.csv(text=getURL("https://raw.githubusercontent.com/opetchey/RREEBES/master/Beninca_etal_2008_Nature/data/nutrients_original.csv"),
skip=7, header=T)
`

The first line loads the RCurl library (which you will need to have installed) so we can use the `getURL()` function. The next line uses the `read.csv()` function to read the data from the URL, with the URL dealt with by the `getURL()` function. Note that the `skip` and `header` function are specific to the nutrients dataset, and are not a part of reading the data from the online repository.