
## Notes

This release is the first for the GOEx pipeline; reducing to 171 species but increasing the overall number of annotations by 2x by including more (and more homogeneous) data for each species.

### Source changes in this release

The following species now use GOEx files produced by UniProt in place of the
files previously provided directly by the contributing groups. Arabidopsis,
tomato and zebrafish had already moved in 2026-03-25; most other species had
moved earlier.

- **Xenbase** (*Xenopus laevis*, *Xenopus tropicalis*): `XENLA-mod.gaf.gz`,
  `XENTR-mod.gaf.gz`
- **CGD** (*Candida* species): `CANAL-mod.gaf.gz`, `CANDC-mod.gaf.gz`,
  `CANGA-mod.gaf.gz`, `CANO9-mod.gaf.gz`, `CANPC-mod.gaf.gz`
- **GeneDB** (*Leishmania major*, *Plasmodium falciparum*, *Trypanosoma
  brucei*): `LEIMA-uniprot.gaf.gz`, `PLAF7-uniprot.gaf.gz`,
  `TRYB2-uniprot.gaf.gz`

GeneDB is no longer actively maintaining GO annotations for these species,
and the GOA team at UniProt has taken over responsibility for them. The
GeneDB annotations carried in the GOA files are still attributed to GeneDB
(`assigned_by`): 5,060 lines for *L. major*, 4,857 for *P. falciparum* and
16,579 for *T. brucei*, compared with 9,701, 10,396 and 19,767 in the
previous GeneDB files (2026-05-19). We are grateful to the GeneDB curators for the many years of
work behind these annotations.

## Errata

While all data files are correct, the products/solr build used a cached ontology; a secondary refresh was run for the solr build and that was put into production. 
