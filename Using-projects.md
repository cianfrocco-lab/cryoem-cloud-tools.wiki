To start a project: from relion project directory: 

$ aws_relion_project_initialize
Initialization complete for project: relion-movie-test

This will put a file into the bucket: {rln-aws-{team}-{keyname}/aws_project_info.txt


List all projects: 
$ aws_relion_listProjects

<pre>Projects on AWS for user mike_oregon:
-----------------------------------------------
rln-aws-leschziner-mike-oregon-import-job001</pre>

This will list all project names from the file {rln-aws-{team}-{keyname}/aws_project_info.txt


List all directories in a given project:
 
<pre>$ aws_relion_listProjects rln-aws-leschziner-mike-oregon-relion-movie-test

Subdirectories in project rln-aws-leschziner-mike-oregon-relion-movie-test for user mike_oregon:
-----------------------------------------------
rln-aws-leschziner-mike-oregon-relion-movie-test-job001</pre>

Clone project information into current directory: 
-> bring down from main project directory rln-aws-{team}-{keyname}-{project}
* .aws_relion
* .aws_project
* aws_relion_costs.txt
