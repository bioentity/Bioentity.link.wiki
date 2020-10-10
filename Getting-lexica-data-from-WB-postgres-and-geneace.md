==Wormbase lexica ==
Current entities linked: http://textpresso-dev.caltech.edu/gsa/worm/known_entities/

*genes
*variations
*transgenes
*rearrangements
*strains
*sequence (CDS)
*clone 
*phenotype - grab from ontology site
*anatomy - grab from ontology site

===WB lexica source and rules for retrieving===
WB FTP site nightly geneace dump:
ftp://ftp.sanger.ac.uk/pub/consortia/wormbase/STAFF/mh6/nightly_geneace/
*retrieve genes, sequence, variations, rearrangements, strains, clones
*transgenes dump was requested 
*removed Phenotype lexicon from linking

to see all table names: 
*SELECT table_schema, table_name FROM information_schema.tables WHERE table_schema = 'public' AND table_name ~ '^obo' AND table_name !~ 'hst$';

===Clone class===
*clones2.ace.gz -
**File name "WB_Clone"
**Column mapping 
***our file -> their value
***ID -> Blank 
***Symbol -> Clone 
***Synonym -> Blank 
***Name -> Blank 
***Notes -> Sequence | Species

===Gene class===
*genes.ace.gz
*ignore all entries with NO "WBGene"ID value in tag Gene
*ignore all entries with NO "Public_name" tag
**File name "WB_Gene"
**Column mapping 
***our file -> their value
***ID -> Gene 
***Symbol -> Public_name 
***Synonym -> CGC_name | Other_name 
***Name -> Blank
***Notes -> Sequence_name | Species | Live/Dead

===Sequence class===
*gene.ace.gz
*ignore all entries with NO "WBGene"ID value in tag Gene
*only apply to those entries with tag Sequence_name
**File name "WB_Sequence"
**Column mapping 
***our file -> their value
***ID -> Gene 
***Symbol -> Sequence_name 
***Synonym -> Public_name | CGC_name | Other_name (note, these tags may be missing)
***Name -> Blank
***Notes -> Species | Live/Dead

===Variation_class===
*variations.ace.gz
**File name "WB_Variations"
**Column mapping 
***our file -> their value
***ID -> Variation 
***Symbol -> Public_name
***Synonym -> Blank
***Name -> Blank
***Notes -> Gene | Live/Dead | Species

===Strain class===
*strains.ace.gz
**File name "WB_Strain"
**Column mapping 
***our file -> their value
***ID -> Strain 
***Symbol -> Strain
***Synonym -> Blank
***Name -> Blank
***Notes -> Genotype | Species | Location

===Rearrangement class===
*rearrangements.ace.gz
**File name "WB_Rearrangement"
**Column mapping 
***our file -> their value
***ID -> Rearragement 
***Symbol -> Rearragement
***Synonym -> Other_name
***Name -> Blank
***Notes -> Strain (pipe separate multiple values)

===Transgene class===
<transgene file on server> -
**File name "WB_Transgene"
**Column mapping 
***our file -> their value
***ID -> Transgene 
***Symbol -> Public_name
***Synonym -> Synonym
***Name -> Summary 
***Notes -> Associated with Strain

==Flybase lexica==
Current entities linked: http://textpresso-dev.caltech.edu/gsa/fly/known_entities/
*gene
*aberrations
*allele
*transgenic_transposons
*transposon_insertions