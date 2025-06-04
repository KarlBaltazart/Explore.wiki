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

**Output file (-o)**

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

**Output file (-o)**


## Example

### Context
You would like to find out about the marker peptides of a fossil organism: Glyptodon, a giant armadillo that became extinct at the end of the Pleistocene. You have : 

- A mass spectrum of Glyptodon (Glyptodon.csv)

- Glyptodon's taxid (listed in the taxonomy file) 

Type the command : 
 <pre> python3 explore.py -s Glyptodon.csv -Tid 2546652 -o Glyptodon.tsv </pre>

By default, the error setting is set to 0.15, deamidation is activated (-d T), substitution score matrices (Collageum_matrix folder), substitution rate files for placental mammals (Gamma_score folder), the metazoan taxonomy (Taxonomy folder) and the peptide table containing seed sequences (Peptide_table folder) are used. 

If the program executes without error, you should obtain two ouput file : Glyptodon.tsv and report.txt

### Results
**1) Glyptodon.tsv**

| Taxon name | Taxon ID | Rank  | Sequence                          | Mass   | PTM  | Marker        | Comment                                                                                                      | Status | Quality |
|------------|----------|-------|----------------------------------|--------|------|----------------|--------------------------------------------------------------------------------------------------------------|--------|---------|
| Glyptodon  | 2546652  | genus | GVQGPPGPAGPR                     | 1105.57| 1H   | COL1A1-508/P1  | peak (1105.583912, 4248.449907) match with *Dasypus novemcinctus*, sequence GVQGPPGPAGPR                     | MS     | 2       |
| Glyptodon  | 2546652  | genus | GVQGPPGPAGPR                     | 1106.56| 1H1D | COL1A1-508/P1  | peak (1106.578786, 4183.950115) match with *Dasypus novemcinctus*, sequence GVQGPPGPAGPR                     | MS     | 2       |
| Glyptodon  | 2546652  | genus | GLHGEFGLPGPAGPR                  | 1477.75| 1H   | COL1A2-484/B   | peak (1477.77725, 6263.602059) match with *Dasypus novemcinctus*, sequence GLHGEFGLPGPAGPR                   | MS     | 2       |
| Glyptodon  | 2546652  | genus | GPSGEPGTAGPPGTAGPQGLLGAPGILGLPGSR| 2957.5 | 4H   | COL1A2-757/G   | peak (2957.388292, 155.538608) match with *Dasypus novemcinctus*, sequence GPSGEPGTAGPPGTAGPQGLLGAPGILGLPGSR | MS     | 2       |
| Glyptodon  | 2546652  | genus | GLTGPIGPPGPAGAAGDKGETGPSGPAGPTGAR| 2841.41| 1H   | COL1A1-586/F   | peak (2841.31483, 920.047978) - deduced from *D. novemcinctus*, sequence GLTGPIGPPGPAGAPGDKGETGPSGPAGPTGAR   | MS     | 1       |
| Glyptodon  | 2546652  | genus | GLTGPIGPPGPAGAAGDKGETGPSGPAGPTGAR| 2857.41| 2H   | COL1A1-586/F   | peak (2857.318401, 85.407048) - deduced from *D. novemcinctus*, sequence GLTGPIGPPGPAGAPGDKGETGPSGPAGPTGAR   | MS     | 1       |
| Glyptodon  | 2546652  | genus | GANGEAGSTGPSGPTGLR               | 1585.76| 0H   | COL1A2-292/P2  | peak (1585.808352, 588.404852) - deduced from *D. novemcinctus*, sequence GANGEAGSTGPSGPPGLR                 | MS     | 1       |
| Glyptodon  | 2546652  | genus | GANGEAGSTGPSGPTGLR               | 1586.74| 0H1D | COL1A2-292/P2  | peak (1586.794417, 2643.191227) - deduced from *D. novemcinctus*, sequence GANGEAGSTGPSGPPGLR                | MS     | 1       |
| Glyptodon  | 2546652  | genus | GPPGESGAAGPVGPIGSR               | 1578.79| 1H   | COL1A2-502/C   | peak (1578.823112, 3887.785162) - deduced from *D. novemcinctus*, sequence GPPGESGAAGPVGSIGSR                | MS     | 1       |
| Glyptodon  | 2546652  | genus | GLPGVAGAGGEPGPLGISGPPGAR         | 2089.07| 3H   | COL1A2-793/D   | peak (2089.054455, 3583.085253) - deduced from *D. novemcinctus*, sequence GLPGVAGAVGEPGPLGISGPPGAR          | MS     | 1       |
| Glyptodon  | 2546652  | genus | TGHPGAVGPAGVR                    | 1191.62| 1H   | COL1A2-978/A   | peak (1191.640556, 1035.804018) - deduced from *D. novemcinctus*, sequence TGHPGAVGPAGIR                     | MS     | 1       |
| Glyptodon  | 2546652  | genus | SGHPGAVGPAGIR                    | 1191.62| 1H   | COL1A2-978/A   | peak (1191.640556, 1035.804018) - deduced from *D. novemcinctus*, sequence TGHPGAVGPAGIR                     | MS     | 1       |
| Glyptodon  | 2546652  | genus | GLTGPIGPPGPAGASGDKGETGPSGPAGPTGAR| 2857.41| 1H   | COL1A1-586/F   | peak (2857.318401, 85.407048) - deduced from *D. novemcinctus*, sequence GLTGPIGPPGPAGAPGDKGETGPSGPAGPTGAR  | MS     | 0       |
| Glyptodon  | 2546652  | genus | GPPGESGAAGPVGSMGSR               | 1586.72| 1H   | COL1A2-502/C   | peak (1586.794417, 2643.191227) - deduced from *D. novemcinctus*, sequence GPPGESGAAGPVGSIGSR                | MS     | 0       |
| Glyptodon  | 2546652  | genus | GPPGESGAAGPVGSIGPR               | 1578.79| 1H   | COL1A2-502/C   | peak (1578.823112, 3887.785162) - deduced from *D. novemcinctus*, sequence GPPGESGAAGPVGSIGSR                | MS     | 0       |
| Glyptodon  | 2546652  | genus | GNPGESGAAGPVGSIGSR               | 1585.76| 1H   | COL1A2-502/C   | peak (1585.808352, 588.404852) - deduced from *D. novemcinctus*, sequence GPPGESGAAGPVGSIGSR                 | MS     | 0       |
| Glyptodon  | 2546652  | genus | GNPGESGAAGPVGSIGSR               | 1586.74| 1H1D | COL1A2-502/C   | peak (1586.794417, 2643.191227) - deduced from *D. novemcinctus*, sequence GPPGESGAAGPVGSIGSR                | MS     | 0       |
| Glyptodon  | 2546652  | genus | GDPGESGAAGPVGSIGSR               | 1586.74| 1H   | COL1A2-502/C   | peak (1586.794417, 2643.191227) - deduced from *D. novemcinctus*, sequence GPPGESGAAGPVGSIGSR                | MS     | 0       |
| Glyptodon  | 2546652  | genus | GPPGHSGAAGPVGSIGSR               | 1576.78| 1H   | COL1A2-502/C   | peak (1576.83613, 2051.244274) - deduced from *D. novemcinctus*, sequence GPPGESGAAGPVGSIGSR                 | MS     | 0       |
| Glyptodon  | 2546652  | genus | GPPGFSGAAGPVGSIGSR               | 1586.79| 1H   | COL1A2-502/C   | peak (1586.794417, 2643.191227) - deduced from *D. novemcinctus*, sequence GPPGESGAAGPVGSIGSR                | MS     | 0       |
| Glyptodon  | 2546652  | genus | GLPGVAGAVGEPGPLGSSGPPGAR         | 2105.06| 3H   | COL1A2-793/D   | peak (2105.026844, 160.637201) - deduced from *D. novemcinctus*, sequence GLPGVAGAVGEPGPLGISGPPGAR           | MS     | 0       |
| Glyptodon  | 2546652  | genus | GLPGVAGAVGEPGPLGASGPPGAR         | 2089.07| 3H   | COL1A2-793/D   | peak (2089.054455, 3583.085253) - deduced from *D. novemcinctus*, sequence GLPGVAGAVGEPGPLGISGPPGAR          | MS     | 0       |
| Glyptodon  | 2546652  | genus | GLPGGAGAVGEPGPLGISGPPGAR         | 2089.07| 3H   | COL1A2-793/D   | peak (2089.054455, 3583.085253) - deduced from *D. novemcinctus*, sequence GLPGVAGAVGEPGPLGISGPPGAR          | MS     | 0       |
| Glyptodon  | 2546652  | genus | GLPGVAGAVGEPGPLGISGPSGAR         | 2105.1 | 2H   | COL1A2-793/D   | peak (2105.026844, 160.637201) - deduced from *D. novemcinctus*, sequence GLPGVAGAVGEPGPLGISGPPGAR           | MS     | 0       |
| Glyptodon  | 2546652  | genus | GLPGVAGAVGEPGPLGISGPAGAR         | 2089.1 | 2H   | COL1A2-793/D   | peak (2089.054455, 3583.085253) - deduced from *D. novemcinctus*, sequence GLPGVAGAVGEPGPLGISGPPGAR          | MS     | 0       |


**2) report.txt**


</body>

</html>




