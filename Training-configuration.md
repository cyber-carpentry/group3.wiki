# Download ImageNet-trained model
# in plantvillage
$ mkdir models
$ cd models
$ wget http://dl.caffe.berkeleyvision.org/bvlc_googlenet.caffemodel

# Edit configuration files
$ cd plantvillage_deeplearning_paper_analysis/googLeNet/color-80-20/finetune
# change paths in train_val.prototxt to /plantvillage/plantvillage_deeplearning_paper_dataset/lmdb
# change snapshot_prefix in solver.prototxt to "/plantvillage/plantvillage_deeplearning_paper_analysis/googLeNet/color-80-20/finetune/snapshots_" and solver_mode to CPU
# change paths in iter_1823.prototxt to /plantvillage/plantvillage_deeplearning_paper_dataset/lmdb
# Figure out which script to use to do the above automatically

# to reduce dataset for checking: 
# change batch size to 1 in train_val.prototxt
# change and max_iter to 2000 in solver.prototxt
# change batch size to 1 in iter_1823.prototxt