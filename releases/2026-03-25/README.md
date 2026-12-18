
## Notes

### Arabidopsis (TAIR), tomato (SGN) and zebrafish (ZFIN) annotation files now come from GOEx

From this release, the source files for `tair.gaf`, `sgn.gaf` and `zfin.gaf`
are the UniProt-produced GOEx files built on the UniProt reference proteomes
(`ARATH_3702_UP000006548.gaf.gz`, `SOLLC_4081_UP000004994.gaf.gz`,
`DANRE_7955_UP000000437.gaf.gz`). They replace the files previously provided
directly by TAIR, SGN and ZFIN (go-site#2652). This is in preparation for the
first full GOEx release (2026-06-19), in which the remaining species move to
GOEx; Arabidopsis, tomato and zebrafish were migrated ahead of the others.
Annotations made by TAIR and ZFIN are still attributed to them
(`assigned_by`), but the files are built differently, so annotation counts
change noticeably. Users tracking these species over time should treat
2026-03-25 as a break in the series.

#### TAIR (NCBITaxon:3702)

Lines assigned by TAIR fell from 136,990 to 105,909 (−31,081):

- **One line per gene instead of one per gene model: about 16,990 lines.**
  TAIR's file repeated each annotation for every gene model (splice form) of a
  locus. The GOEx file has one line per gene. No gene-level annotation is
  lost. Almost all of these lines were ISM (13,997) and HDA (2,595).
- **Genes no longer in the file: 10,744 lines on 3,520 genes.**
  - 6,229 lines on 2,032 loci known only from mutant phenotypes, with no mapped
    sequence (mostly ND, 5,488; IMP, 522)
  - 3,330 lines on 1,126 non-coding RNA genes (tRNA, lncRNA, snoRNA, rRNA,
    and others)
  - 696 lines on 215 genes, mostly miRNA genes (579 lines)
  - 489 lines on 147 protein-coding genes
- **Annotations no longer present on genes that remain in the file: about
  3,350 lines.**

TAIR-internal reference identifiers were replaced by GO_REFs or dropped where
a PMID was also cited. As a result, TAIR references fell by 12,238 while PMIDs
fell by only 414.

Total Arabidopsis annotations rose by 49,998 because the GOEx file includes
the electronic annotations from UniProt and InterPro (IEA +79,698).

The GOEx file is based on the TAIR10.1 assembly (GCA_000001735.2). The TAIR12
assembly and annotation (GCA_978657495.1, February 2026) are not yet in
UniProt, so they are not yet in GO. Expect further changes to Arabidopsis
annotations when they are incorporated.

#### ZFIN (NCBITaxon:7955)

Lines assigned by ZFIN fell from 163,304 to 29,724 (−133,580):

- **Electronic annotations: 128,840 lines.** The 2026-01-23 release used
  ZFIN's full file, which included IEA annotations assigned by ZFIN from
  InterPro2GO (65,959), UniProtKB keyword (58,584) and EC (4,297) mappings.
  These are no longer in the file. Equivalent mappings now come from InterPro
  and UniProt in the GOEx file. Total zebrafish IEA lines, all sources, went
  from 172,691 to 77,672. Note that ZFIN-assigned counts in 2026-01-23 were
  themselves unusually high (2025-10-10: 32,004).
- **Non-IEA annotations: 34,464 to 29,724 lines (−4,740).**
  - 4,380 lines on 1,613 genes no longer in the file: mostly protein-coding
    genes (3,683 lines) and miRNA genes (571 lines); mostly ND (2,673) and
    IMP (1,183)
  - the remainder are changes on genes still in the file

#### SGN (NCBITaxon:4081)

SGN is no longer actively maintaining GO annotations for tomato, and the GOA
team at UniProt has taken over responsibility for tomato annotations. The
tomato file now contains annotations maintained by GOA and other contributing
groups. The 1,346 annotations previously provided by SGN, most of them based
on experimental evidence, are not included in this file. We are grateful to
the SGN curators for their work on tomato gene function.

## Errata

The per-evidence-code counts in `go-stats.json`
(`annotations.by_model_organism[<taxon>].by_evidence`) and in the
model-organism table of `go-annotation-changes.tsv` are wrong for one code per
evidence group. That code is reported with the total of the whole group (for
Arabidopsis: IPI, ISM and HDA). This affects all model organisms and all
recent releases, not only this one. `by_evidence_cluster` and the per-taxon
totals are correct. See geneontology/go-stats#21.
