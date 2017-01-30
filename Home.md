# Running AWS resources through the Relion-2 GUI

When you want to submit a job to run on AWS for 2D classification, 3D classification, and 3D refinement:  

* Submit to queue? **YES**
* Queue name: {not used, leave default}
* Queue submit command: **qsub_aws**
* Standard submission script: /home/michaelc/Scripts/AWS/relion_qsub.sh {Should be default}

Note:
* All job parameters do NOT matter in the GUI. The AWS command on the back end takes care of all of that, so don't worry about setting any flags / GPUs / MPI processes


