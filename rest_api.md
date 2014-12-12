#REST API
The most common way to interact with MSViz backend is via the REST API. The full documentation is described by swagger under http://YOUR_HOST/docs/index.html.
Nevertheless, here are the main command, given that your server is in development mode.

### Sequences
####Load a fasta file

    curl -X POST                                   \
         --form source=M_100                       \
         --form fasta=@test/resources/M_100.fasta  \
         http://localhost:9000/sequence/fasta

####List all sources
All the source tags (from the `source` argument in the load call).

    curl http://localhost:9000/sequence/list-sources

### Experimental data
#### Load an mgf file as a run

    curl -X POST                                    \
         --form mgf=@test/resources/F001644.mgf     \
         --form run-id=mascot-test                  \
         http://localhost:9000/exp/msrun


#### Delete a run
All experimental data related to a run *mascot-test*  can be deleted by the url:

    curl -X DELETE http://localhost:9000/exp/msrun/mascot-test


### Matches
A match is the relation between a peptide and a spectrum (PSM), or two spectra (SSM) etc.

#### Load an mzid

    curl -i -X POST --form mgf=@test/resources/M_100.mgf --form run-id=M_100 http://localhost:9000/exp/msrun


#### List all PSMs

    curl http://localhost:9000/match/psms-by-runid/rafts1_123spectra | jq .

#### delete a list of psms

    curl -X DELETE http://localhost:9000/match/rafts1_123spectra