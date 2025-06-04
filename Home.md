# Explore
The Explore module is designed to search for unknown marker peptide sequences in species for which mass spectra information is available. This module generates marker peptide candidates by computing sequences that differ by one substitution from known peptide sequences, and suggests to the user a set of possible candidate peptides.

## **USAGE**
### 1) Defaults parameters : mammals
<pre>
python3 explore --mammals
  -s    MS SPECTRA          MS spectra used to filter peptides according to mass (TSV file)
  -e    ERROR               Error margin tolerance for matching peaks
  -d    DEAMIDATION         Applies deamidation (+0.98402 m/z) to candidate peptides (T/F)
  -Tid  TAXONOMIC ID        Taxonomic identifier of the species with unknown marker peptides
  -o    OUTPUT              Output file
  </pre>

**MS Spectra and Error Margin (-s, -e)**

These parameters work together to restrict results to candidate peptides whose computed mass is close to peaks found in the experimental MS spectra.

-s: A TSV file with mass spectrometry peaks.

-e: Mass tolerance allowed when matching predicted peptide masses to observed peaks.

**Deamidation (-d)**

When this option is specified, a mass shift of +0.98402 m/z is added to account for potential deamidation events on candidate peptides.

**Taxonomy ID and File (-Tid)**

These parameter provide taxonomic context permiting research.

### 2) Advanced parameters 
<pre>
python3 explore
  -p    PEPTIDE TABLE       Peptide table containing known peptide sequences (TSV file)
  -s    MS SPECTRA          MS spectra used to filter peptides according to mass (TSV file)
  -e    ERROR               Error margin tolerance for matching peaks
  -d    DEAMIDATION         Applies deamidation (+0.98402 m/z) to candidate peptides (T/F)
  -Tid  TAXONOMIC ID        Taxonomic identifier of the species with unknown marker peptides
  -t    TAXONOMY FILE       Taxonomy file containing species metadata (TSV file)
  -G1   COL1A1 ALIGNMENT    Sequence alignment file for the COL1A1 helical region (Fasta file)
  -G2   COL1A2 ALIGNMENT    Sequence alignment file for the COL1A2 helical region (Fasta file)
  -o    OUTPUT              Output file
  </pre>

**Peptide Table (-p)**

The peptide table contains peptide sequences from known species. It is used as the reference set to identify one-substitution variants that could serve as potential markers in unknown species. This file must be in TSV format.

**MS Spectra and Error Margin (-s, -e)**

These parameters work together to restrict results to candidate peptides whose computed mass is close to peaks found in the experimental MS spectra.

-s: A TSV file with mass spectrometry peaks.

-e: Mass tolerance allowed when matching predicted peptide masses to observed peaks.

**Deamidation (-d)**

When this option is specified, a mass shift of +0.98402 m/z is added to account for potential deamidation events on candidate peptides.

**Taxonomy ID and File (-Tid, -t)**

These parameters provide taxonomic context.

-Tid: NCBI Taxonomic ID of the target species

-t: A TSV taxonomy file containing mappings between taxonomic IDs and species names.

**Alignments (-G1, -G2)**

FASTA files containing multiple sequence alignments of the helical regions of:

COL1A1 (-G1)

COL1A2 (-G2)

These alignments are used to create a gamma file and subsitution matrix showing the substitution rate and score for each site. 

## Example

### Context
You would like to find out about the marker peptides of a fossil organism: Glyptodon, a giant armadillo that became extinct at the end of the Pleistocene. You have : 

- A mass spectrum of Glyptodon (Glyptodon.csv)

- Glyptodon's taxid (listed in the taxonomy file) 

Type the command : 
 <pre> python3 explore.py -s Glyptodon.csv -Tid 2546652 </pre>

By default, the error setting is set to 0.15, deamidation is activated (-d T), substitution score matrices (Collageum_matrix folder), substitution rate files for placental mammals (Gamma_score folder), the metazoan taxonomy (Taxonomy folder) and the peptide table containing seed sequences (Peptide_table folder) are used. 

If the program executes without error, you should obtain three output files: a match file (Glyptodon_match.tsv) , a neighbour file (Glyptodon_neighbour.tsv) and an additional neighbour file (Glyptodon_neighbourf_supp.tsv).

### Results
1. Match file

| PTM   | Code           | Sequence                              | Mass        | m/z         | I           | Gx_p_count | Gy_p_count | Taxon name           | Rank    | Gene   | Begin | End |
|-------|----------------|----------------------------------------|-------------|-------------|-------------|------------|------------|-----------------------|---------|--------|--------|-----|
| 1O    | COL1A1-508/P1  | GVQGPPGPAGPR                          | 1105.574883 | 1105.583912 | 4248.449907 | 3          | 1          | Dasypus novemcinctus | Species | COL1A1 | 679    | 690 |
| 1O1D  | COL1A1-508/P1  | GVQGPPGPAGPR                          | 1106.558903 | 1106.578786 | 4183.950115 | 3          | 1          | Dasypus novemcinctus | Species | COL1A1 | 679    | 690 |
| 1O    | COL1A2-484/B   | GLHGEFGLPGPAGPR                       | 1477.754638 | 1477.777250 | 6263.602059 | 2          | 1          | Dasypus novemcinctus | Species | COL1A2 | 574    | 588 |
| 4O    | COL1A2-757/G   | GPSGEPGTAGPPGTAGPQGLLGAPGILGLPGSR     | 2957.496306 | 2957.388292 | 155.538608  | 3          | 4          | Dasypus novemcinctus | Species | COL1A2 | 847    | 879 |
| 4O1D  | COL1A2-757/G   | GPSGEPGTAGPPGTAGPQGLLGAPGILGLPGSR     | 2958.480326 | 2958.384578 | 624.179676  | 3          | 4          | Dasypus novemcinctus | Species | COL1A2 | 847    | 879 |

This file lists peptides from the unknown taxon that correspond to peptides from the known taxon. Seed taxa (here, Dasypus novemctincus) are determined using the Taxid and correspond to the species taxonomically closest to the unknown taxon. 

2. Neighbour file

Marker peptides that have not been written to the match file are subject to a neighbourhood search. The best candidates are written to the neighbour file.

| PTM | Code           | Generated_sequence                           | Seed_sequence                             | Seed_taxa             | Mass             | m/z        | I          | Gx_p_count | Gy_p_count | number_sub_x | number_sub_y | Position | Score de substitution | I_stand | abs_SiteLik       | Etat de la prediction |
|-----|----------------|-----------------------------------------------|--------------------------------------------|------------------------|------------------|------------|------------|-------------|-------------|---------------|---------------|----------|------------------------|---------|--------------------|------------------------|
| 1O  | COL1A1-586/F   | GLTGPIGPPGPAGAAGDKGETGPSGPAGPTGAR            | GLTGPIGPPGPAGAPGDKGETGPSGPAGPTGAR          | Dasypus novemcinctus  | 2841.4125748554  | 2841.31483 | 920.047978 | 6           | 1           | 0             | 1             | 600      | 0.0                    | 100.0   | 26.8160039748885   | Très bon candidat      |
| 2O  | COL1A1-586/F   | GLTGPIGPPGPAGAAGDKGETGPSGPAGPTGAR            | GLTGPIGPPGPAGAPGDKGETGPSGPAGPTGAR          | Dasypus novemcinctus  | 2857.4074898554  | 2857.318401| 85.407048  | 6           | 1           | 0             | 1             | 600      | 0.0                    | 9.282890679859742 | 26.8160039748885 | Très bon candidat      |
| 1O  | COL1A2-502/C   | GPPGESGAAGPVGPIGSR                           | GPPGESGAAGPVGSIGSR                         | Dasypus novemcinctus  | 1578.78706024894 | 1578.823112| 3887.785162| 3           | 1           | 1             | 0             | 515      | 1.0                    | 100.0   | 42.1034350663624   | Très bon candidat      |
| 3O  | COL1A2-793/D   | GLPGVAGAGGEPGPLGISGPPGAR                     | GLPGVAGAVGEPGPLGISGPPGAR                   | Dasypus novemcinctus  | 2089.0672585942  | 2089.054455| 3583.085253| 2           | 3           | 0             | 1             | 801      | 1.0                    | 100.0   | 44.8130953835638   | Très bon candidat      |
| 1O  | COL1A2-978/A   | TGHPGAVGPAGVR                                | TGHPGAVGPAGIR                              | Dasypus novemcinctus  | 1191.62289547631 | 1191.640556| 1035.804018| 1           | 1           | 1             | 0             | 989      | 5.0                    | 100.0   | 38.2084958177048   | Très bon candidat      |
| 1O  | COL1A2-978/A   | SGHPGAVGPAGIR                                | TGHPGAVGPAGIR                              | Dasypus novemcinctus  | 1191.62289547631 | 1191.640556| 1035.804018| 1           | 1           | 0             | 1             | 978      | 4.0                    | 100.0   | 56.9218971852148   | Très bon candidat      |


3. Neighbour supplementaries file

An additional file of lower quality candidate peptides is issued as a supplementary analysis. These peptides have a low probability of being the correct sequence but are still provided to give the user an overview of the results produced by the programme.


PTM | Code | Generated_sequence | Seed_sequence | Seed_taxa | Mass | m/z | I | Gx_p_count | Gy_p_count | number_sub_x | number_sub_y | Position | Score de substitution | I_stand | abs_SiteLik | Etat de la prediction
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
1O | COL1A1-586/F | GLTGPIGPPGPAGASGDKGETGPSGPAGPTGAR | GLTGPIGPPGPAGAPGDKGETGPSGPAGPTGAR | Dasypus novemcinctus | 2857.40748947496 | 2857.318401 | 85.407048 | 6 | 1 | 0 | 1 | 600 | -1.0 | 9.282890679859742 | 26.8160039748885 | Mauvais candidat
1O | COL1A2-502/C | GPPGESGAAGPVGSMGSR | GPPGESGAAGPVGSIGSR | Dasypus novemcinctus | 1586.7227457402198 | 1586.794417 | 2643.191227 | 2 | 1 | 0 | 1 | 516 | 4.0 | 67.98707019192022 | 21.8463480215052 | Candidat moyen
1O | COL1A2-502/C | GPPGESGAAGPVGSIGPR | GPPGESGAAGPVGSIGSR | Dasypus novemcinctus | 1578.78706024894 | 1578.823112 | 3887.785162 | 3 | 1 | 1 | 0 | 518 | 1.0 | 100.0 | 19.708568788154 | Mauvais candidat
1O | COL1A2-502/C | GNPGESGAAGPVGSIGSR | GPPGESGAAGPVGSIGSR | Dasypus novemcinctus | 1585.75648839665 | 1585.808352 | 588.404852 | 1 | 1 | 1 | 0 | 503 | -2.0 | 15.134705943918616 | 21.2957561151481 | Mauvais candidat
1O1D | COL1A2-502/C | GNPGESGAAGPVGSIGSR | GPPGESGAAGPVGSIGSR | Dasypus novemcinctus | 1586.74050839665 | 1586.794417 | 2643.191227 | 1 | 1 | 1 | 0 | 503 | -2.0 | 67.98707019192022 | 21.2957561151481 | Mauvais candidat
1O | COL1A2-502/C | GDPGESGAAGPVGSIGSR | GPPGESGAAGPVGSIGSR | Dasypus novemcinctus | 1586.74050397934 | 1586.794417 | 2643.191227 | 1 | 1 | 1 | 0 | 503 | -9.0 | 67.98707019192022 | 21.2957561151481 | Mauvais candidat
1O | COL1A2-502/C | GPPGHSGAAGPVGSIGSR | GPPGESGAAGPVGSIGSR | Dasypus novemcinctus | 1576.7826435748402 | 1576.83613 | 2051.244274 | 2 | 1 | 1 | 0 | 506 | -9.0 | 52.761255792868326 | 32.7086353511309 | Mauvais candidat
1O | COL1A2-502/C | GPPGFSGAAGPVGSIGSR | GPPGESGAAGPVGSIGSR | Dasypus novemcinctus | 1586.79214562938 | 1586.794417 | 2643.191227 | 2 | 1 | 1 | 0 | 506 | -9.0 | 67.98707019192022 | 32.7086353511309 | Mauvais candidat
3O | COL1A2-793/D | GLPGVAGAVGEPGPLGSSGPPGAR | GLPGVAGAVGEPGPLGISGPPGAR | Dasypus novemcinctus | 2105.06217321376 | 2105.026844 | 160.637201 | 2 | 3 | 1 | 0 | 809 | 1.0 | 4.483209012833387 | 18.1491435310378 | Mauvais candidat
3O | COL1A2-793/D | GLPGVAGAVGEPGPLGASGPPGAR | GLPGVAGAVGEPGPLGISGPPGAR | Dasypus novemcinctus | 2089.0672585942 | 2089.054455 | 3583.085253 | 2 | 3 | 1 | 0 | 809 | 1.0 | 100.0 | 18.1491435310378 | Mauvais candidat
3O | COL1A2-793/D | GLPGGAGAVGEPGPLGISGPPGAR | GLPGVAGAVGEPGPLGISGPPGAR | Dasypus novemcinctus | 2089.0672585942 | 2089.054455 | 3583.085253 | 2 | 3 | 1 | 0 | 797 | 1.0 | 100.0 | 22.8854792722749 | Mauvais candidat
2O | COL1A2-793/D | GLPGVAGAVGEPGPLGISGPSGAR | GLPGVAGAVGEPGPLGISGPPGAR | Dasypus novemcinctus | 2105.09855834204 | 2105.026844 | 160.637201 | 2 | 2 | 0 | 1 | 813 | 1.0 | 4.483209012833387 | 23.5258585145744 | Mauvais candidat
2O | COL1A2-793/D | GLPGVAGAVGEPGPLGISGPAGAR | GLPGVAGAVGEPGPLGISGPPGAR | Dasypus novemcinctus | 2089.10364372248 | 2089.054455 | 3583.085253 | 2 | 2 | 0 | 1 | 813 | 1.0 | 100.0 | 23.5258585145744 | Mauvais candidat
1O | COL1A2-978/A | TGHPGAVGPAGMR | TGHPGAVGPAGIR | Dasypus novemcinctus | 1223.59496647631 | 1223.639487 | 271.599435 | 1 | 1 | 1 | 0 | 989 | 6.0 | 26.221121976763754 | 38.2084958177048 | Candidat moyen
1O | COL1A2-978/A | TGHPGTVGPAGIR | TGHPGAVGPAGIR | Dasypus novemcinctus | 1235.64911022415 | 1235.641826 | 328.512888 | 1 | 1 | 1 | 0 | 983 | 3.0 | 31.715737947639433 | 54.6456439580812 | Mauvais candidat
1O | COL1A2-978/A | TGHPGGVGPAGIR | TGHPGAVGPAGIR | Dasypus novemcinctus | 1191.62289547631 | 1191.640556 | 1035.804018 | 1 | 1 | 1 | 0 | 983 | 3.0 | 100.0 | 54.6456439580812 | Mauvais candidat
0O | COL1A2-978/A | TGHAGAVGPAGIR | TGHPGAVGPAGIR | Dasypus novemcinctus | 1163.62798047631 | 1163.613009 | 228.566601 | 1 | 0 | 0 | 1 | 981 | 1.0 | 22.066587600358197 | 17.2934362617309 | Mauvais candidat
1O | COL1A2-978/A | TGNPGAVGPAGIR | TGHPGAVGPAGIR | Dasypus novemcinctus | 1182.62256112314 | 1182.630225 | 944.33909 | 1 | 1 | 1 | 0 | 980 | 1.0 | 91.16966854631376 | 30.0075111946093 | Mauvais candidat
1O | COL1A2-978/A | TGHPGAVGPAGAR | TGHPGAVGPAGIR | Dasypus novemcinctus | 1163.59159534803 | 1163.613009 | 228.566601 | 1 | 1 | 1 | 0 | 989 | 1.0 | 22.066587600358197 | 38.2084958177048 | Mauvais candidat
0O | COL1A2-978/A | TGHVGAVGPAGIR | TGHPGAVGPAGIR | Dasypus novemcinctus | 1191.65928060459 | 1191.640556 | 1035.804018 | 1 | 0 | 0 | 1 | 981 | -2.0 | 100.0 | 17.2934362617309 | Mauvais candidat
1O | COL1A2-978/A | MGHPGAVGPAGIR | TGHPGAVGPAGIR | Dasypus novemcinctus | 1235.63135198503 | 1235.641826 | 328.512888 | 1 | 1 | 0 | 1 | 978 | -3.0 | 31.715737947639433 | 56.9218971852148 | Mauvais candidat
0O | COL1A2-978/A | TGHMGAVGPAGIR | TGHPGAVGPAGIR | Dasypus novemcinctus | 1223.63135160459 | 1223.639487 | 271.599435 | 1 | 0 | 0 | 1 | 981 | -5.0 | 26.221121976763754 | 17.2934362617309 | Mauvais candidat


</body>

</html>




