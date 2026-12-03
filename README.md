# CNS orthology browser

Interactive browser for the CNS-based orthology calls of Mosquna, Karpovsky and Efroni, "Regulatory sequence conservation identifies functional orthologs in crops".

Choose a reference genome (Arabidopsis, tomato, common bean, *Brachypodium* or lettuce) and a gene to see, for each of 37 genomes, its protein homologs ranked by the number of the reference gene's conserved noncoding sequences (CNSs, Conservatory V10 atlas) they retain, with per-age retention and protein similarity.

The site is static: `index.html` reads gzipped tab-separated shards from `data/{reference}/` (`genes.tsv.gz`, gene list with PLAZA 5.0 descriptions; `sNN.tsv.gz`, calls hashed by gene ID into 16 shards).

Shard line formats:
- `G  ref_gene  target  call  n_protein_candidates  eligible_total  eligible_by_level(6)  cns_ortholog  margin`
- `C  ref_gene  target  candidate  cns_score  norm_bitscore  pct_identity  retained_by_level(6)  cns_status  protein_status`

Levels: family, order, rosids/asterids, eudicots (dicots_monocots), angiosperms, vascular plants.
