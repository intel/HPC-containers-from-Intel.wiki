They are multiple ways to create a traditional HPC cluster on a Cloud providers. In this example, we are using [Elasticluster](https://github.com/gc3-uzh-ch/elasticluster) 

> Note, if you are going to use Elasticluster, you must install it in your "gold image" that you will use in your image_id or use an Intel customized image

After you navigate and login to your console.cloud.google.com:

1. Create and start a tiny VM on GCP
2. In your tiny VM, create a conda environment and install dependencies:

         $ conda create -n elasticluster python=2.7
         $ source activate elasticluster
         $ conda install -c anaconda openssl libffi 
 
3. Download and install elasticluster:

         $ git clone https://github.com/gc3-uzh-ch/elasticluster.git
         $ cd elasticluster/
         $ pip install --upgrade pip
         $ pip install -e .
         $ elasticluster list-templates             # Test the installation. 
 
4. Configure Elasticluster
   
  Edit the ~/.elasticluster/config file as appropriate to create a cluster. 
 
Here is an example of a config file that create a cluster with 4 n1-standard-96 (Intel SKL) :
[elasticluster.gcp.config](https://github.com/intel/Intel-HPC-Container/blob/master/elasticluster.gcp.config)

 Find more examples [here](http://gc3-uzh-ch.github.io/elasticluster/)

#### PS:  It is recommended to create a costume image then use it to create your cluster by providing its link in the image_id inside your ~/.elasticluster.config. 

### Usage: 
* Start slurm cluster with the name `myfirstcluster`

        $ elasticluster start mycluster -n myfirstcluster
 

* SSH to the frontend node:

        $ elasticluster ssh myfirstcluster`

* Upload files for the front node:

          $ elasticluster sftp myfirstcluster
          $ put $files
### Success!
I have now a 4 node cluster with a head node that are all configured to ssh between each other and have the home directory shared between them. 