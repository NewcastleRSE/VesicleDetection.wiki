# Welcome to the VesicleDetection wiki!

This wiki will be used to store instructions for use of the code and information about decisions made in development to aid future users.


## Generating labelled data for synaptic activation detection

One aim of this project is to attain a model that can detect synaptic activation from the surrounding structures, size and shape of a bouton. 
This is utilising the number of PC+ (activated) vesicles in the synapse as a label for activation. 

The pipeline for data generation:

1. Run the base vesicle detection model prediction over your training data file. To do this, run `python apply.py <raw file> <trained model checkpoint> n` where the raw file expects a zarr, and the model checkpoint should be taken from a previous successful training run. ’n’ is a flag to prevent visualisation of results, this can be set to ‘y’ instead to output a visualisation.
_Comet_ on Comet this is run through comet_predict.sh. Modify this script to change the input parameters as you desire, then submit to the queue with `sbatch comet_predict.sh`.
2. Run the results through a clustering algorithm DBscan. We have found the best parameter set for this so far to be eps: 6, ms: 60.
From the base directory of the repository, run:
`python src/clustering/cluster_vesicles [prediction_path] [clusters_path] [eps] [min_samples]`
where the prediction path is the path to the zarr predict folder produced by step 1. The clusters_path is the save file name. 
If you wish to run for multiple parameters as a scan to find what works best, there is a shell script `cluster_loop.sh` which can be edited for the range of parameters to try, and then run from the clustering directory with `./cluster_loop.sh`.
3. The clustering will produce an `.npz` file. This can then be used to create a masked zarr file. To do this run:
`python src/clustering/parallel_masking.py <raw_zarr_path> <output_zarr_path> <clusters_path> --n_jobs 8 —plot`
The raw zarr path is for the original zarr file used for training (‘raw’ subfolder), the output is the save filename. Recommend putting this in the same zarr container as the original but named ‘mask’ or similar. The clusters path is for the nspz produced in step 2. —plot is an optional flag for plotting and —n_jobs lets you specify the parallel cores. 
4. Once you are happy with the mask, this can then be chopped into crops with the cluster centre as the centrepoint of the crop, in order to produce a set of training data. 
Run this with: `python src/clustering/crop_clusters_parallel.py --raw_path <zarr_predict> --masked_path <zarr_masked> --npz <clustering_npz> --out_dir <output_filename> --n_jobs 8`
5. Then you need to create the labels. This can be done with `python get_cluster_counts.py <clusters.npz> <prediction.zarr> <output.csv>` This will create a csv file with the name and save location specified in the output.csv argument. This will contain cluster ids, positive counts.