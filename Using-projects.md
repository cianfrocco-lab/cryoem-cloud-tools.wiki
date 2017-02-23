To start a project: from relion project directory: 

<pre>$ aws_relion_project_initialize "{description in double quotes}"

Initialization complete for project: relion-movie-test</pre>

This will put a file into the bucket: {rln-aws-{team}-{keyname}/aws_project_info.txt


List all projects: 
<pre>$ aws_relion_listProjects 

Projects on AWS for user mike_oregon:

Project name			Description
-----------------------------------------------
relion-movie-test		 testing</pre>
This will list all project names from the file {rln-aws-{team}-{keyname}/aws_project_info.txt


List all directories in a given project:
 
<pre>$ aws_relion_listProjects relion-movie-test

Subdirectories & files in project relion-movie-test for user mike_oregon:
-----------------------------------------------
motioncorr-job192/
motioncorr-job193/
motioncorr-job196/
motioncorr-job197/
motioncorr-job198/</pre>

Clone project information into current directory: 
-> bring down from main project directory rln-aws-{team}-{keyname}-{project}
* .aws_relion
* .aws_project
* aws_relion_costs.txt
* whole directory ? 
