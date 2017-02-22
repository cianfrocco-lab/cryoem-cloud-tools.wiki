To start a project: from relion project directory: 

$ aws_relion_project_initialize
Initialization complete for project: relion_movie_test

List all projects: 
$ aws_relion_listProjects

<pre>Projects on AWS for user mike_oregon:
-----------------------------------------------
rln-aws-leschziner-mike-oregon-import-job001</pre>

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
