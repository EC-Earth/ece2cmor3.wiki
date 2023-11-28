Welcome to the ece2cmor3 wiki!


# General description

# Installation
See [here](https://github.com/EC-Earth/ece2cmor3/blob/master/README.md) or at the [ece2cmor3 install instruction at the ec-earth portal](https://dev.ec-earth.org/projects/cmip6/wiki/Installation_of_ece2cmor3).

# GitHub Deprecation Notice

Migrate from https to ssh for the EC-Earth/ece2cmor Github by following the [instruction how to change from https to ssh](https://github.com/EC-Earth/ece2cmor3/wiki/instruction-how-to-change-from-https-to-ssh).

# Recommended strategies
See [Recommended strategies page](https://github.com/EC-Earth/ece2cmor3/wiki/Recommended-strategies)

# EC-Earth3 ESGF errata
See [EC-Earth3 ESGF errata](https://github.com/EC-Earth/ece2cmor3/wiki/EC-Earth3-ESGF-errata) for an overview of issues which have (not yet) been reported at the  [errata service](https://errata.es-doc.org/static/index.html).

# Activate the old clear sky (`rsdscs` & `rldscs`) output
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


# Known issues
See [Known issues](https://github.com/EC-Earth/ece2cmor3/wiki/Known-issues)

# Cold case issues
To keep the issue list a bit short and actual, issues which are not really solved but which have no expected progress can be listed here.

See [Cold case issues](https://github.com/EC-Earth/ece2cmor3/wiki/Cold-case-issues)