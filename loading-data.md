Let's assume we have a variable to the backend REST server

    ms_viz_url=http://localhost:9000

#Loading fasta sequence
## The latest uniprot_sprot sequence
We download the latest version from the web and load it locally

    uniprot_url="ftp://ftp.uniprot.org/pub/databases/uniprot"

    #get the current uniprot_sprot released version
    ver=$(wget -qO - $uniprot_url/relnotes.txt | head -1 | cut -f3 -d" ")

    #defines the local file (and remove enventual copies)
    loc_fasta=/tmp/uniprot_sprot_$ver.fasta
    rm -f $loc_fasta $loc_fasta.gz

    #download and uncompres the fasta file
    wget -O $loc_fasta.gz \
         $uniprot_url/current_release/knowledgebase/complete/uniprot_sprot.fasta.gz
    gunzip $loc_fasta.gz

    #upload the sequence
    #loading takes less than a minute to store 500k sequences on a laptop
    time curl -X POST                                                \
              --data-binary @$loc_fasta                              \
              $ms_viz_url/sequences/uniprot_sprot_$ver.fasta/fasta

## Any fasta
Warning: the fasta_name must be unique among all the sources

    time curl -X POST                                \
              --form source=your_fasta_name          \
              --form fasta=@your_fasta_file          \
              $ms_viz_url/sequence/fasta

#Loading a peaklist (MGF format)

    curl -X POST --form runId=M_100                     \
                 --form mgf=@test/resources/M_100.mgf   \
                 $ms_viz_url/exp/msrun

#Loading identification results (mzIdent format)

    curl -X POST --form searchId=test-a                 \
                 --form runId=M_100                     \
                 --form mzid=@test/resources/M_100.mzid \
                 $ms_viz_url/match/psms
