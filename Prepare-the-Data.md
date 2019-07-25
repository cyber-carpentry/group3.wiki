Bind mount and run caffe docker image
$ docker run -itv ${HOME}/group3:/plantvillage bvlc/caffe:cpu sh
$ cd ..

# Install modules (add to Dockerfile)
$ pip install lmdb 
$ apt-get update
$ apt-get install vim

# Create folders and edit files
$ cd /plantvillage/plantvillage_deeplearning_paper_dataset
$ mkdir lmdb
$ cd lmdb
$ mkdir color-80-20
$ cd ../..
# edit create_data_distribution.py: 
# line 63: INPUT_FOLDER +"/color"
# line 86: train_probs = [80]

# Run edited data creation commands
$ python create_data_distribution.py # if you get an error about raspberry_healthy, run it again
# copy from generate_data_color-80-20.sh and run:
$ python create_db.py -b lmdb -s -r squash -c 3 -e jpg -C gzip -m lmdb/color-80-20/mean.binaryproto  lmdb/color-80-20/train.txt lmdb/color-80-20/train_db 256 256
$ python create_db.py -b lmdb -s -r squash -c 3 -e jpg -C gzip lmdb/color-80-20/test.txt lmdb/color-80-20/test_db 256 256