$ cd /plantvillage/plantvillage_deeplearning_paper_analysis/googLeNet/color-80-20/finetune
$ mkdir hdf5_dumps
$ caffe test -model test_prototxts/iter_1823.prototxt -weights /plantvillage/googLeNet_color-80-20_finetune/snapshots__iter_1823.caffemodel -iterations 2 &> ./test_logs/iter_1823.log
Error detected in HDF5 (1.8.16) thread 140403358030528