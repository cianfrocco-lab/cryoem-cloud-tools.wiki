For movie alignment: 
* Adding '--binnedMicsOnly' into the extra command space of the Relion GUI will only download binned by 4 micrographs to your local machine, saving the full micrographs on the cloud
* Including s3-{bucketname} into Input movies STAR file will have script start with movies already on the cloud
* Will look for path to gain ref locally or on s3 (and will skip gain ref in bucket if it comes across it)

For CTF estimation: 
* Including s3-{bucketname} into Input movies STAR file will have script start with movies already on the cloud
* Only supporting Gctf at this time