The `rsdscs` (SW downwelling radiative flux at the surface) and `rldscs` (LW downwelling radiative flux at the surface) can be reverted (see [this commit](https://github.com/EC-Earth/ece2cmor3/commit/d0a134c33d8025cf105fb576f4b208768884d28e#diff-025894a61a5ef7f02c609fcb3373f1964f55f5388bf475c7e819bcb3e81249c2)) to the previous erroneous EC-Earth3 CMIP6 state in order to produce comparable output with earlier CMIP6 experiments if one wishes [#772](https://github.com/EC-Earth/ece2cmor3/issues/772). Just run:
``` 
 cd ece2cmor/scripts
 ./switch-on-off-old-clear-sky-output.py activate-old-clear-sky-output
```
And for deactivateing run:
```
 cd ece2cmor/scripts
 ./switch-on-off-old-clear-sky-output.py deactivate-old-clear-sky-output
```