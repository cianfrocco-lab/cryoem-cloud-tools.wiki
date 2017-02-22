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
 

Clone project information into current directory: 
-> bring down from main project directory rln-aws-{team}-{keyname}-{project}
* .aws_relion
* .aws_project
* aws_relion_costs.txt
