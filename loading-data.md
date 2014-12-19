Let's assume we have a variable to the backend REST server

    ms_viz_url=http://localhost:9000

# Loading the last uniprot_sprot sequence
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
    time curl -X POST                          \
              --form source=uniprot_sprot_$ver \
              --form fasta=@$loc_fasta         \
              $ms_viz_url/sequence/fasta