
# How to run iRAP in a nutshell

Once iRAP is installed and [configured](https://github.com/nunofonseca/irap/wiki/2---How-to-install-and-update-iRAP#finish-the-configuration):

1. Prepare your  configuration/control file (an example is available in docs/myexp.conf)
2. Add the required data to the data directory (see [example](http://github.com/nunofonseca/irap/wiki/7-Quick-Example) for a brief explanation):
 * reference genome (file in FASTA format)
 * annotation (file in GTF format)
 * reads  (files in FASTQ format or BAM format - since version 0.3.0)

3. Dry run to check if all required input files are in place

       `irap conf=myexp.conf -n`

alternatively, if processing single-cell data then irap_sc program should be used

       `irap_sc conf=myexp.conf -n`

4. Run the analysis (this may take a long time)
    * Minimal command line options, e.g.,

       `irap conf=myexp.conf`
alternatively, if processing single-cell data       
       `irap_sc conf=myexp.conf`
       
    * Define or override options given in the configuration file, e.g.,

       `irap conf=myexp.conf mapper=tophat1 quant_method=htseq1 de_method=deseq`
       `irap_sc conf=myexp.conf mapper=tophat1 quant_method=htseq1 de_method=deseq`       
    * Use the irap_lsf command to speed up the analysis by exploiting multiple computers in a cluster with the LSF job scheduler. irap_lsf accepts the same parameters as irap but splits the analysis into multiple jobs, e.g,

       `irap_lsf conf=myexp.conf` 

       `irap_lsf conf=myexp.conf mapper=tophat1 quant_method=htseq1 de_method=deseq`

     When processing single-cell data provide the -s option
            `irap_lsf -s conf=myexp.conf`
	    
     More details [here](http://github.com/nunofonseca/irap/wiki/LSF).

5. Check the  results
    * Check the status of the files (created files versus expected files)

       `irap [your options used to run the analysis] status` 

6. Get the list of programs used, their version and citation (if available)

       `irap [your options used to run the analysis] show_citations`

7. Generate an HTML report based on the results produced (this may take a long time to complete)

       `irap [same options used to run the analysis] report`
    * Use the irap_report_lsf command to speed up the report generation by exploiting multiple  computers in a cluster with the LSF job scheduler. 

       `irap_report_lsf conf=myexp.conf` 
    * To regenerate the HTML report after adding/removing samples or contrasts from the configuration file

       `irap [same options used to run the analysis] clean_report`

       `irap [same options used to run the analysis] report`
      
----

# Features under development

Setup and upload some results as tracks to a web based genome browser (this may take a long time to complete).  
       `irap [same options used to run the analysis] report_browser browser=y`