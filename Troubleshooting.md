#Troubleshoot mctoolsr issues

##Installation issues

###Rcpp not installed
On Fedora (or other linux distributions) installing devtools can sometimes cause problems. If Rcpp is not installed try this in R:

`install.packages("Rcpp")`  
`install.packages("devtools")`

You may also need to install some system packages from the repository. On Fedora 22 try

`sudo dnf -y install libcurl libcurl-devel`

as per this discussion: http://stackoverflow.com/questions/20923209/problems-installing-the-devtools-package

For help installing devtools on other linux distributions see:  
http://stackoverflow.com/questions/20923209/problems-installing-the-devtools-package  
http://stackoverflow.com/questions/30794035/install-packagesdevtools-on-r-3-0-2-fails-in-ubuntu-14-04