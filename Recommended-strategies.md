# Recommended strategies

## Cmorisation of a restarted experiment

The cmorisation of a restarted experiment, for instance when a scenario experiment has been restarted from the historical run, requires some additional care:

1. Add an output/ifs/001 directory with ICM*+000000 files. You can link to the ICM*+000000 files from the previous experiment, but you have to rename the links (because of the new experiment name).

2.  If your experiment starts with leg N than you have to create a new directory output/ifs/N-1 and **move** the first files (e.g. ICM*+201412) from output/ifs/N to output/ifs/N-1

This strategy has been suggested in [#430](https://github.com/EC-Earth/ece2cmor3/issues/430#issuecomment-503214252)  and is successfully tested.