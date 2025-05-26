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
  -d    DEAMIDATION         Applies deamidation (+0.98402 m/z) to candidate peptides
  -Tid  TAXONOMIC ID        Taxonomic identifier of the species with unknown marker peptides
  -t    TAXONOMY FILE       Taxonomy file containing species metadata (TSV file)
  -ali1 COL1A1 ALIGNMENT    Sequence alignment file for the COL1A1 helical region
  -ali2 COL1A2 ALIGNMENT    Sequence alignment file for the COL1A2 helical region </pre>

