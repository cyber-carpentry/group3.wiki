We made some changes to the data processing files (used in this tutorial), so that only color images split into 80% train/20% test would be used. For more configurations, see [`Mohanty et al. 2016`](<https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5032846/>) and their [`github`](<https://github.com/spMohanty/PlantVillage-Dataset>).

```
# Edit create_data_distribution.py: 
# line 63: INPUT_FOLDER +"/color"
# line 86: train_probs = [80]
```