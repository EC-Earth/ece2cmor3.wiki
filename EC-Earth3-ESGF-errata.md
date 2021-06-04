At the [errata service](https://errata.es-doc.org/static/index.html) all CMIP6 errata can be found.

To keep an overview of EC-Earth3 errata (ones not yet reported at the errata service, ones reported, and also ones which have been solved at the ESGF node and thus are marked as resolved at the errata service), we can report them at this wiki page on alphabetic order of the cmor name. Here we list `ece2cmor3` related errata (and whether they can be fixed with the [cmor-fixer](https://github.com/EC-Earth/cmor-fixer) yet):

| cmor variable name | table(s) | erratum status | issue(s) |ece2cmor status|[cmor-fixer v3.0](https://github.com/EC-Earth/cmor-fixer/blob/master/README.md)| experiment(s) | institute(s) | member(s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| longitude | all | reported, partly solved | [#553](https://github.com/EC-Earth/ece2cmor3/issues/553) [#731](https://dev.ec-earth.org/issues/731) | fixed | yes | all | all | all |
| longitude vertices | all | reported for [NSC data nodes](https://errata.es-doc.org/static/view.html?uid=6804896b-ef47-5b9d-8358-dfd004aecd57) | [#625](https://github.com/EC-Earth/ece2cmor3/issues/625) [#808](https://dev.ec-earth.org/issues/808) | fixed | yes | all | all | all |
| [evspsbl](http://clipc-services.ceda.ac.uk/dreq/u/089961a3af4d54d5fb045cf3750e760c.html) | Amon, Eday, CF3hr |  reported for [NSC data nodes](https://errata.es-doc.org/static/view.html?uid=eafbed67-e604-e87f-b4e1-5940ec54c2df) | [#768](https://dev.ec-earth.org/issues/768#note-13) | fixed | yes | all | all | all |
| [hfdsl](http://clipc-services.ceda.ac.uk/dreq/u/5d2b76d0-0e25-11e7-bdeb-ac72891c3257.html) | Eday | not reported | [#620](https://github.com/EC-Earth/ece2cmor3/issues/620) | | no | all | all | all |
|[msftbarot](http://clipc-services.ceda.ac.uk/dreq/u/5edcb9a162e51d0a2c8d42a75bed04ef.html)  | Omon  | not reported | [#763](https://dev.ec-earth.org/issues/763) |  |  |  |  |
| [rsdscs](http://clipc-services.ceda.ac.uk/dreq/u/d0a35d5c99a0aa93ad4069cfe83bf748.html) | Amon, Eday, CF3hr | not reported | [#826](https://dev.ec-earth.org/issues/826) [#934](https://dev.ec-earth.org/issues/934)| | no | all | all | all |
| upwelling fluxes: [rsut](http://clipc-services.ceda.ac.uk/dreq/u/b907fef85d4c9571a9457ee1b259bb8f.html), [rsutcs](http://clipc-services.ceda.ac.uk/dreq/u/12e0369ff0ba1a6f1a84e0d9565d4b07.html),...  | 3hr, Amon, CFday, day, E3hr | [reported, fixed](https://errata.es-doc.org/static/view.html?uid=1c049e7e-c8c1-263c-bdec-98f9ac220357) | [#599](https://github.com/EC-Earth/ece2cmor3/issues/599) | fixed | no | PRIMAVERA | KNMI | r1i1p1f1 |
| [siconca](http://clipc-services.ceda.ac.uk/dreq/u/5914ab90-9e49-11e5-803c-0d0b866b59f3.html) | SImon, SIday | reported for [NSC data nodes](https://errata.es-doc.org/static/view.html?uid=c6fa7e9f-c544-ed21-9fc5-a911d86b680f) | [#627](https://github.com/EC-Earth/ece2cmor3/issues/627) | fixed | yes | all | all | all |
| * | all LPJ-G vars | reported for [NSC data nodes](https://errata.es-doc.org/static/view.html?uid=2d6bdc84-5dd6-499b-9de2-3aefbdf4c582) | [#830](https://dev.ec-earth.org/issues/830) | | n/a | EC-Earth3-Veg-LR | SMHI | * |
| [ifs land masked vars](https://github.com/EC-Earth/ece2cmor3/issues/671#issuecomment-730595167) | several | not yet | [#671](https://github.com/EC-Earth/ece2cmor3/issues/671)  [#686](https://github.com/EC-Earth/ece2cmor3/issues/686) [#922](https://dev.ec-earth.org/issues/922)| fixed v1.7.0 | not possible<br>[#691](https://github.com/EC-Earth/ece2cmor3/issues/691) [omit_mask](https://b2share.eudat.eu/records/f7de9a85cbd443269958f0b80e7bc654) | all | all | all |
| [soil type related](https://github.com/EC-Earth/ece2cmor3/issues/684#issuecomment-774037986) | several | not yet |  [#684](https://github.com/EC-Earth/ece2cmor3/issues/684) [#954](https://dev.ec-earth.org/issues/954) | fixed v1.7.0 | not possible | all | all | all |
| [rlds](http://clipc-services.ceda.ac.uk/dreq/u/70d7d6fc0e9c2f14624a0270bf2b99b9.html) | Amon, day, 3hr | not yet | [#953](https://dev.ec-earth.org/issues/953) |  |  |all | all | all |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
