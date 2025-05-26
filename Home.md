# Explore
The Explore module is designed to search for unknown marker peptide sequences in species for which mass spectra information is available. This module generates marker peptide candidates by computing sequences that differ by one substitution from known peptide sequences, and suggests to the user a set of possible candidate peptides.

## **USAGE**
<pre>
python3 explore
  -p    PEPTIDE TABLE       Peptide table containing known peptide sequences (TSV file)
  -s    MS SPECTRA          MS spectra used to filter peptides according to mass (TSV file)
  -e    ERROR               Error margin tolerance for matching peaks
  -mx1  COL1A1 MATRIX X     Substitution matrix used for x positions in the Gxy pattern of the COL1A1 helical region (CSV file)
  -mx2  COL1A2 MATRIX X     Substitution matrix used for x positions in the Gxy pattern of the COL1A2 helical region (CSV file)
  -my1  COL1A1 MATRIX Y     Substitution matrix used for y positions in the Gxy pattern of the COL1A1 helical region (CSV file)
  -my2  COL1A2 MATRIX Y     Substitution matrix used for y positions in the Gxy pattern of the COL1A2 helical region (CSV file)
  -d    DEAMIDATION         Applies deamidation (+0.98402 m/z) to candidate peptides (T/F)
  -Tid  TAXONOMIC ID        Taxonomic identifier of the species with unknown marker peptides
  -t    TAXONOMY FILE       Taxonomy file containing species metadata (TSV file)
  -G1   COL1A1 ALIGNMENT    Sequence alignment file for the COL1A1 helical region (Fasta file) or gamma file (CSV file)
  -G2   COL1A2 ALIGNMENT    Sequence alignment file for the COL1A2 helical region (Fasta file) or gamma file (CSV file) </pre>

### Peptide Table (-p)
The peptide table contains peptide sequences from known species. It is used as the reference set to identify one-substitution variants that could serve as potential markers in unknown species. This file must be in TSV format.

### MS Spectra and Error Margin (-s, -e)
These parameters work together to restrict results to candidate peptides whose computed mass is close to peaks found in the experimental MS spectra.

-s: A TSV file with mass spectrometry peaks.

-e: Mass tolerance allowed when matching predicted peptide masses to observed peaks.

### Substitution Matrices (-mx1, -mx2, -my1, -my2)
The substitution matrices define the allowable amino acid changes at specific positions in the Gxy pattern of helical regions of collagen:

x position: defined by -mx1 for COL1A1 and -mx2 for COL1A2

y position: defined by -my1 for COL1A1 and -my2 for COL1A2

These files must be in CSV format and contain substitution scores.

### Deamidation (-d)
When this option is specified, a mass shift of +0.98402 m/z is added to account for potential deamidation events on candidate peptides.

### Taxonomy ID and File (-Tid, -t)
These parameters provide taxonomic context.

-Tid: NCBI Taxonomic ID of the target species

-t: A TSV taxonomy file containing mappings between taxonomic IDs and species names.

### Alignments (-G1, -G2)
FASTA files containing multiple sequence alignments of the helical regions of:

COL1A1 (-G1)

COL1A2 (-G2)

These alignments are used to create a gamma file showing the substitution rate for each site. By default, a gamma file is supplied (.csv).

## Example

You would like to find out about the marker peptides of a fossil organism: Glyptodon, a giant armadillo that became extinct at the end of the Pleistocene. You have : 

- A mass spectrum of Glyptodon (Glyptodon.csv)

- Glyptodon's taxid (listed in the taxonomy file) 

Type the command : 
 <pre> python3 explore.py -s Glyptodon.csv -Tid 2546652 </pre>

By default, the error setting is set to 0.15, deamidation is activated (-d T), substitution score matrices (Collageum_matrix folder), substitution rate files for placental mammals (Gamma_score folder), the metazoan taxonomy (Taxonomy folder) and the peptide table containing seed sequences (Peptide_table folder) are used.



