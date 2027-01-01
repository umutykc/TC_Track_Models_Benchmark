# TC_Track_Models_Benchmark
A benchmark of two five-member heteroscedastic MLP ensembles, evaluated on an identical SID-grouped temporal split and a physics-informed feature set. One model is residual-anchored on a four-level Ridge steering baseline; the other predicts directly. The study compares how each design represents predictive uncertainty in cyclone track forecasting.

The dataset is not present due to the maximum file size allowed on github. But to build the same csv file, first obtain the ibrtacs.ALL.list.v04r01 csv file, then please run IBTrACS_satellite_filter -> era5_icechunk_pull -> final_dataset_parser in this respective order. A web service provider is recommended for pulling the data from era5 since obtaining data locally may take exceedingly long amounts of time.

All the ipynb notebooks have the outputs ready.
