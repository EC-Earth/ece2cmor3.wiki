At the [errata service](https://errata.es-doc.org/static/index.html) all CMIP6 errata can be found.

To keep an overview of EC-Earth3 errata (ones not yet reported at the errata service, ones reported, and also ones which have been solved at the ESGF node and thus are marked as resolved at the errata service), we can report them at this wiki page on alphabetic order of the cmor name. Here we list `ece2cmor3` related errata (and whether they can be fixed with the [cmor-fixer](https://github.com/EC-Earth/cmor-fixer) yet):

| cmor variable name | table(s) | erratum status | issue(s) |[cmor-fixer](https://github.com/EC-Earth/cmor-fixer/blob/master/README.md)| experiment(s) | institute(s) | member(s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| longitude | all | reported, partly solved | [#553](https://github.com/EC-Earth/ece2cmor3/issues/553) [#731](https://dev.ec-earth.org/issues/731) | yes | all | all | all |
| longitude vertices | all | not reported | [#625](https://github.com/EC-Earth/ece2cmor3/issues/625) [#808](https://dev.ec-earth.org/issues/808) | to do** | all | all | all |
| [evspsbl](http://clipc-services.ceda.ac.uk/dreq/u/089961a3af4d54d5fb045cf3750e760c.html) | Amon, Eday, CF3hr |  not reported | [#768](https://dev.ec-earth.org/issues/768#note-13) | yes* | all | all | all |
| [hfdsl](http://clipc-services.ceda.ac.uk/dreq/u/5d2b76d0-0e25-11e7-bdeb-ac72891c3257.html) | Eday | not reported | [#620](https://github.com/EC-Earth/ece2cmor3/issues/620) | no | all | all | all |
|[msftbarot](http://clipc-services.ceda.ac.uk/dreq/u/5edcb9a162e51d0a2c8d42a75bed04ef.html)  | Omon  | not reported | [#763](https://dev.ec-earth.org/issues/763) |  |  |  |  |
| [rsdscs](http://clipc-services.ceda.ac.uk/dreq/u/d0a35d5c99a0aa93ad4069cfe83bf748.html) | Amon, Eday, CF3hr | not reported | [#826](https://dev.ec-earth.org/issues/826) | no | all | all | all |
| rsut, rsutcs  |  | not reported | [#599](https://github.com/EC-Earth/ece2cmor3/issues/599) | no | PRIMAVERA |  |  |
| [siconca](http://clipc-services.ceda.ac.uk/dreq/u/5914ab90-9e49-11e5-803c-0d0b866b59f3.html) | SImon, SIday | reported for [NSC data nodes](https://errata.es-doc.org/static/view.html?uid=c6fa7e9f-c544-ed21-9fc5-a911d86b680f) | [#627](https://github.com/EC-Earth/ece2cmor3/issues/627) | yes* | all | all | all |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |

\* Implemented in the latest master branch `v2.2`, and will be part of the next `cmor-fixer` release.

** Implemented in a branch, technically successfully tested - but the used data quality needs discussion.