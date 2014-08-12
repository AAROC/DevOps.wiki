# August 2014 Accounting Campaign - #AAROCAPEL2014

# Campaign overview

 * ***Leader***: Bouchra Rahim (CNRST, MAGRID)
 * ***Start***: 11/08/2014 
 * ***End***: 20/08/2014 

## Motivation 
Accounting is a big deal - for many obvious reasons. While many sites have local accounting, a global, comprehensive accounting system is necessary for interoperability (and is a requirement of the EGI.eu interoperability). 

The accounting system we are using is the APEL accounting system, which consists of a client installed on the sites, which interacts with the Compute Elements, reporting usage to a regional server. The regional server publishes data and summaries to the central [EGI accounting service](https://accounting.egi.eu), which can be used to generate reports of usage. 

## Description of work to be done
 * ***ROC*** : Deployment and integration of the regional accounting server.
 * ***Sites*** : The APEL client needs to be installed on the CE (or a local machine which can interact with the CE.

The regional server has been installed and configured. After a very long and confusing period, we are successfully publishing data from at least 2 SAGrid sites (ZA-UJ, ZA-WITS-CORE) and one MAGRID site (MA-01-CNRST). There is a major difference between the APEL client for EMI/UMD2 and EMI/UMD3. 

The procedure to follow is described by EGI at [https://wiki.egi.eu/wiki/MAN09_Accounting_data_publishing](https://wiki.egi.eu/wiki/MAN09_Accounting_data_publishing)

Test