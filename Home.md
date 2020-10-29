The following is a list of tasks that are required for omics pipeline productionalization:

* Automation:
  * Replace notebooks by command line functions
  * Automate the preprocessing step
  * Automate the postprocessing step
  * Link all steps together
* Code maintenance:
  * Save the dockers of the workflows on GC docker repository
  * Save WDL files on GitHub
  * Save script which are on GCS on GitHub
  * Sync workflows to the GitHub version
* Documentation:
  * Document the workflows and code
* Enhancements:
  * Create a master docker image shell with all required installations
  * Consolidate all the workflows for each pipeline into one master workflow (by doing task imports)
  * Function to auto-upload WDL scripts to terra and update the workflows
  * All workflows with our scripts need to get the file from a git pull of our github (so that it is always up to date)
  * Record and save the commit hash during the pipeline run
  * Submit each pipeline through Sparklespray (SNV, CNV, fusion, expression)
  * Implement embarrassingly parallel slow jobs using Sparklespray (e.g. Skyros/DMC/Public taiga uploads)
  * Implement a function to auto-upload WDL scripts to Terra and update the workflows
  * Implement QCs for comparison to older data as a form of continuous integration
* Cost reduction:
  * Implement a function to auto erase useless data after a run is finished/failed
  * Use GP buckets instead of cclebams
* Data consolidation:
  * Consistent disease naming, subtype, etc
  * Find SM-IDs for bam files
  * Complete Media Type and condition
  * Analyze data from different sources collectively (add CCLF data in our workspaces)
