# set up directories for container
$ mkdir caffeprep1
$ cd caffeprep1
$ mkdir src

# write Dockerfile
$ vi Dockerfile
# paste Dockerfile contents above

# copy script files into directory
$ cd ~/group3/plantvillage_deeplearning_paper_dataset
$ cp create_data_distribution.py ~/caffeprep1/src

# edit script files
$ cd ~/caffeprep1/src
$ vi create_data_distribution.py
# edit the input path (relative to app): /input_images/plantvillage_deeplearning_paper_dataset/raw

# create directions for cloning github data
$ cd ~/caffeprep1/src
$ vi get_test_data.sh
# paste the following:
#!/usr/bin/env bash
cd ../input_images
git clone https://github.com/salathegroup/plantvillage_deeplearning_paper_dataset

# build Docker image
$ cd ~/caffeprep1
$ docker build -t INSERT-YOUR-DOCKER-USERNAME/caffeprep1 .

# create volumes on local 
$ docker volume create input_images
$ docker volume create image_list

# to check the contents of the volume on local
$ docker volume inspect input_images
# copy the mountpoint path
$ sudo ls INSERT-MOUNTPOINT-PATH

# add data to input volume
$  docker run --mount source=input_images,destination=/input_images --rm INSERT-YOUR-DOCKER-USERNAME/caffeprep1 sh get_test_data.sh

# run analysis and put output in output volume
$  docker run --mount source=input_images,destination=/input_images \
    --rm INSERT-YOUR-DOCKER-USERNAME/caffeprep1