The HiCnv workflow has been set up to work with PBS-Torque or on a local machine, the workflow will automatically submit each rule as a PBS-Torque job. To include your job management  system you must create a profile as specified [here](https://snakemake.readthedocs.io/en/stable/executing/cluster.html). To run with this workflow make sure to save your profile is under `workflow/profiles`. Ideally you would start from the main directory and do the following:
<pre>
cp -r /home/jreyna/jreyna/projects/HiCnv/workflow/profiles/pbs-torque /home/jreyna/jreyna/projects/HiCnv/workflow/profiles/&#60;your new profile&#62;
</pre>
Then modify `/home/jreyna/jreyna/projects/HiCnv/workflow/profiles/&#60;your new profile&#62;/qsub.py` and more specificially change the line 
<pre>
cmd = 'qsub -l walltime=200:00:00,mem={}mb,nodes={}:ppn={} -o {} -e {} {}'
</pre>
to match your job submission command.