# run Docker container, connecting the group3 folder to the container and naming it "plantvillage"
$ docker run -itv ${HOME}/group3:/plantvillage aekendig/caffeprep sh

# test the first script
$ cd plantvillage/plantvillage_deeplearning_paper_dataset
$ python /app/create_data_distribution.py