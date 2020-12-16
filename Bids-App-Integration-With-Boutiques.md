To integrate your BIDS app in CBRAIN you should have: 

* A Singularity container or a Docker container. In case of a Docker container, it will be converted into a Singularity container before running your tool in CBRAIN (it is transparent to the user). 

* A Boutiques descriptor see the [getting started page of Boutiques](https://nbviewer.jupyter.org/github/boutiques/tutorial/blob/master/notebooks/boutiques-tutorial.ipynb#Publishing-your-own-tool) to get the information about how to write a Boutiques descriptor. The information about the Singularity container could be in the Boutiques descriptor like this: 

>     "container-image":{
>        "image":"image_path_on_singularity_hub",
>        "index":"shub://",
>        "type":"singularity"
>     }


Once you have a boutique descriptor you should place it into `cbrain_plugins/cbrain-plugins-neuro/cbrain_task/bids_app_handler/bids_app_descriptors` on portal side and bourreau side. Then you should restart both of them. 