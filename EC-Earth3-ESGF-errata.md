At the [errata service](https://errata.es-doc.org/static/index.html) all CMIP6 errata can be found.

To keep an overview of EC-Earth3 errata (ones not yet reported at the errata service, ones reported, and also ones which have been solved at the ESGF node and thus are marked as resolved at the errata service), we can report them at this wiki page on alphabetic order of the cmor name. Here we list `ece2cmor3` related errata (and whether they can be fixed with the [cmor-fixer](https://github.com/EC-Earth/cmor-fixer) yet):

| cmor variable name | table(s) | erratum status | experiment(s) | institute(s) | member(s) | issue(s) |[cmor-fixer](https://github.com/EC-Earth/cmor-fixer/blob/master/README.md)|
| --- | --- | --- | --- | --- | --- | --- | --- |
| longitude | all | reported, partly solved | all | all | all | [#553](https://github.com/EC-Earth/ece2cmor3/issues/553) [#731](https://dev.ec-earth.org/issues/731) | yes |
| longitude vertices | all | not reported | all | all | all | [#625](https://github.com/EC-Earth/ece2cmor3/issues/625) [#808](https://dev.ec-earth.org/issues/808) | to do |
| [evspsbl](http://clipc-services.ceda.ac.uk/dreq/u/089961a3af4d54d5fb045cf3750e760c.html) | Amon, Eday, CF3hr |  not reported | all | all | all | [#768](https://dev.ec-earth.org/issues/768#note-13) | to do |
| [hfdsl](http://clipc-services.ceda.ac.uk/dreq/u/5d2b76d0-0e25-11e7-bdeb-ac72891c3257.html) | Eday | not reported | all | all | all | [#620](https://github.com/EC-Earth/ece2cmor3/issues/620) | no |
|[msftbarot](http://clipc-services.ceda.ac.uk/dreq/u/5edcb9a162e51d0a2c8d42a75bed04ef.html)  | Omon  | not reported |  |  |  | [#763](https://dev.ec-earth.org/issues/763) |  |
| rsut, rsutcs  |  | not reported | PRIMAVERA |  |  | [#599](https://github.com/EC-Earth/ece2cmor3/issues/599) | no |
| [siconca](http://clipc-services.ceda.ac.uk/dreq/u/5914ab90-9e49-11e5-803c-0d0b866b59f3.html) | SImon, SIday | not reported | all | all | all | [#627](https://github.com/EC-Earth/ece2cmor3/issues/627) | to do |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |