This is a detailed description of the NGS-PrimerPlex use without GUI and docker image.
First, you need to download NGS-PrimerPlex github files.
![image](https://user-images.githubusercontent.com/14273556/91248710-77809600-e77f-11ea-85ae-4c08d299516c.png)
Save it to a desired folder and unzip. You will get the folder NGS-PrimerPlex-master. Next steps you will need to do in the command-line (terminal in linux).
![Terminal](https://user-images.githubusercontent.com/14273556/91249330-dd215200-e780-11ea-849c-96aa81d6e7ce.png)
Run script of automatic installation (install_for_linux.sh). It requires admin right, so run it with sudo:
![installation1](https://user-images.githubusercontent.com/14273556/91249656-7e100d00-e781-11ea-82d2-9981ef78815a.png)
This script will install all necessary dependencies. Now you need to get reference genome (if you still don't have). It can be the reference genome of any organism. Ideally, it should be the reference genome with good annotation, e.g. for E. coli there are many genomes available, but not all of them have good annotation. However, annotation will influence only the process of automatic target region extraction. Other procedures can be carried out with any reference genome or even with any FASTA-file that you would like to use as reference (e.g. gene sequences). To prepare human reference genome

