Welcome to the Bioentity.link wiki!
=Rules for entity recognition in text=
[[Linking Rules]]

=Forming lexica from each database=
All lexica should have column headers: <br>
ID   Symbol   Synonym   Notes(imported, not shown)  Name (not imported)

Lexicon import script only ingests 4 columns and changes the name and order in the lexicon viewer
In viewer
Public = symbol
ID = ID
Synonym = synonym
Comments = curator comments - not searchable

*ID is the Database specific ID, this is used to form the URL
*Symbol = entity that is recognized and linked in the article, public name
*Synonym = other possible names used by authors for the entity in question, not to be linked but ideally used for possible linking
*Name = full official name for the entity - do not link
*Notes = other possibly relevant information attached to the entity that may help identify unambiguously the entity

==Wormbase lexica ==
''Current entities linked: http://textpresso-dev.caltech.edu/gsa/worm/known_entities/''
*genes
*variations
*transgenes
*rearrangements
*strains
*sequence (CDS)
*clone (need to remove all plasmid objects - use AddGene lexicon for these objects)
*phenotype
*anatomy (do not link for now - this is for post production implementation and will require multiple rounds of optimization)

===WB lexica source and rules for retrieving===
WB FTP site nightly geneace dump:
ftp://ftp.sanger.ac.uk/pub/consortia/wormbase/STAFF/mh6/nightly_geneace/
*retrieve genes, sequence, variations, rearrangements, strains, clones
http://tazendra.caltech.edu/~acedb/karen/hyperlink_dumps/trp_data.txt
*transgenes 
''NOTE: Phenotypes have been removed from linking''

If needing to access entities from postgres (local Caltech curation database) to see all table names: 
*SELECT table_schema, table_name FROM information_schema.tables WHERE table_schema = 'public' AND table_name ~ '^obo' AND table_name !~ 'hst$';

===Clone class===
db source: ftp://ftp.sanger.ac.uk/pub/consortia/wormbase/STAFF/mh6/nightly_geneace/clones2.ace.gz
groovy script: ingest_wormbase_clones2.groovy
input: clones2.ace
**File name "WB_Clone"
**Column mapping 
***our file -> their value
***ID -> Blank -> need to duplicate Symbol into this column
***Symbol -> Clone 
***Synonym -> Blank 
***Name -> Blank 
***Notes -> Sequence | Species
 
===Gene class===
db source: ftp://ftp.sanger.ac.uk/pub/consortia/wormbase/STAFF/mh6/nightly_geneace/genes.ace.gz
groovy script: ingest_wormbase_genes.groovy
input: genes.ace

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
db source: ftp://ftp.sanger.ac.uk/pub/consortia/wormbase/STAFF/mh6/nightly_geneace/genes.ace.gz
groovy script: ingest_wormbase_sequence.groovy
input: gene.ace.gz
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
db source ftp://ftp.sanger.ac.uk/pub/consortia/wormbase/STAFF/mh6/nightly_geneace/variations.ace.gz
groovy script: ingest_wormbase_variations.groovy
input: variations.ace
**File name "WB_Variations"
**Column mapping 
***our file -> their value
***ID -> Variation 
***Symbol -> Public_name
***Synonym -> Other_name
***Name -> Blank
***Notes -> Gene | Live/Dead | Species

<pre style="color: red"> The final list needs to be divided into four different files
* var_symbol variations with public names; this list should include gk alleles with 4 or less digits
* var_gk\d{6} gk alleles with 6+ digits
* var_no_symbol variations with no public names (symbol)
* var_dead variations that are dead

using text editor - BBedit/Textwrangler use Process Line Containing... Text menu function to Delete matched lines and Copy to new Document

* var_symbol variations with public names; this list should include gk alleles with 4 or less digits
* var_gk\d{6} -> Choose grep search for gk\d{6} - will find lines that contain gk alleles with 6 or more digits
* var_no_symbol -> choose Tab stop WBVar - will find lines that have WBVarID in Symbol column
* var_dead variations that are dead - Choose Dead - will find lines with Dead in 

06/14/2018 
* WB_var_no_symbol -- 958,121 lines
* WB_var_symbol -- 88,560 lines
* WB_var_gk\d{6} -- 863,883 lines
* WB_var_dead -- 211,236 lines (do not actually need to keep, will not be uploading)
Copy over commen-outed lines to top of files
</pre>

===Strain class===
db source: ftp://ftp.sanger.ac.uk/pub/consortia/wormbase/STAFF/mh6/nightly_geneace/strains.ace.gz
groovy script: ingest_wormbase_strains.groovy
input: strains.ace
**File name "WB_Strain"
**Column mapping 
***our file -> their value
***ID -> Strain 
***Symbol -> Strain
***Synonym -> Blank
***Name -> Blank
***Notes -> Genotype | Species | Location

===Rearrangement class===
db source: tp://ftp.sanger.ac.uk/pub/consortia/wormbase/STAFF/mh6/nightly_geneace/rearrangements.ace.gz
groovy script: ingest_wormbase_rearrangements.groovy
input: rearrangements.ace
**File name "WB_Rearrangement"
**Column mapping 
***our file -> their value
***ID -> Rearragement 
***Symbol -> Rearragement
***Synonym -> Other_name
***Name -> Blank
***Notes -> Strain (pipe separate multiple values)

===Transgene class===
*grab from http://tazendra.caltech.edu/~acedb/karen/hyperlink_dumps/trp_data.txt  these data are generated on an nightly cron job from a script on tazendra here:   /home/acedb/karen/cronjobs/hyperlink_dumps/get_trp_data.pl
**File name "WB_Transgene"
**Column mapping 
***our file -> their value
***ID -> Transgene 
***Symbol -> Public_name
***Synonym -> Synonym
***Name -> Summary 
***Notes -> Associated with Strain


==Flybase lexica==
===DB Source file=== Synonyms flat file (updated each FB release, every ~2 months) from the current FlyBase release.
 ftp site: ftp://ftp.flybase.net/releases/current/precomputed_files/synonyms/fb_synonym_fb_<latest_release>.tsv.gz

Note the directory structure specifies ‘/current/‘ rather than hard-coding any particular FB release
Currently, the synonyms file within that directory is called: "fb_synonym_fb_2017_01.tsv.gz”
So any scripts that pull in this file would need to be aware that the “2017_01” bit will change each release, but the rest of the filename stays the same.  (e.g. at the next release, the file will be called "fb_synonym_fb_2017_02.tsv.gz”

Original GSA fly markup entity classes : http://textpresso-dev.caltech.edu/gsa/fly/known_entities/
===Forming lexica===
Synonyms files contain all entities, create separate files for each entity class based on primary FBid as follows:  
*gene = FBgn#######
*allele = FBal#######
*aberrations = FBab#######
*transgenic transposons = FBtp#######
*transposon insertions = FBti#######

File name "fb_synonym_fb_<current release>.tsv.gz"
*Column mapping 
**our file -> their value
**ID -> primary_FBid 
**Symbol -> current_symbol
**Synonym ->  symbol_synonym(s) 
**Name -> current_fullname 
**Notes -> fullname_synonym(s)

===For symbol identification in the article===  
*gene (FBgn#######)
This one is tricky, since it can be highly variable. Approved symbols shouldn’t contain any of the following characters /, \, {, }, <, >, [, ], ;, * or spaces. There are some gene classes with common prefixes (from http://flybase.org/wiki/FlyBase:Nomenclature; *n designates the chromosome, m a distinguishing symbol, and a a gene whose phenotype is modified by an enhancer or suppressor): 
Class	Prefix used in gene symbol * 
anonymous gene 	anon-
enhancer	e(a)m, E(a)m
female sterile	fs(n)m, Fs(n)m
lethal	l(n)m
male sterile	ms(n)m, Ms(n)m
male & female sterile 	mfs(n)m, Mfs(n)m 
maternal	mat(n)m, Mat(n)m 
meiotic mutant	mei-
Minute	M(n)m
mitotic mutant	mit(n)m, Mit(n)m
mutagen sensitive	mus
resistance	rst(n)m, Rst(n)m 
suppressor	su(a)m, Su(a)m
'tumor'	tu(n)m, Tu(n)m

Gene annotation IDs (basically placeholders until they are replaced by a symbol/name based on a reference) have a 2 letter prefix (CG for protein coding genes, CR for non-protein coding genes) followed by a four or five digit integer. There are also some nice rules on the nomenclature page (section 2.6) regarding special cases of genes (http://flybase.org/wiki/FlyBase:Nomenclature#Special_cases)

*allele  (FBal#######)
Classical alleles consist of a gene symbol followed by a superscripted identifier (generally some mixture of letters which may or may not be capitalised and numbers, often Greek characters are used). Many authors use genesymbol[-] or [-]/[-] to designate a null or genesymbol[+] or [+]/[+] to designate a wild-type allele so would be good to ignore those. 

*aberrations (FBab#######)
"Chromosome aberrations have names that consist of a prefix, indicating the class of aberration, an indication of the chromosome, or chromosomes (or their arms) involved contained within parentheses and a specific designation which identifies the particular rearrangement.”

*transgenic transposons (FBtp#######)
These generally consist of ends{construct-symbol}. 
The ‘ends’ could be any of the below list, plus PBac. Inside the {} ends can be pretty variable.
Transposon ends		Transposon family
P	=	P-element
H	=	H-element (hobo)
I	=	I-element
M	=	mariner-element
Mi	=	Minos-element

*transposon insertions (FBti#######)
Insertions of transgenic transposons have the form ends{construct-symbol}insertion-identifier. These could be insertions of constructs above, followed by something to identify where the insertion is - this could be a gene or allele symbol or a polytene chromosome location or some number/code to make it unique. There are also a number of insertions using a generic TI{TI} element, generally following the following rules: TI{m}genesymbol[allelesuperscript] - the ‘m’ inside the {} ends could be a variety of letters to represent whatever has been inserted, such as GAL4 or TI or EGFP etc. This is generally followed by the unique allele identifier (gene symbol followed by superscript designating the allele)

==SGD lexica==
Current entities linked are genes, mutants, and proteins, these are all identified from the gene name, so there is only one file in the gsa yeast lexicon directory (gene)
 http://textpresso-dev.caltech.edu/gsa/yeast/known_entities/

The list of entities in this class is formed using the file at 
 http://downloads.yeastgenome.org/chromosomal_feature/SGD_features.tab
then several rules are used to extract only the relevant entities. 

===DB Source file===
https://downloads.yeastgenome.org/curation/chromosomal_feature/SGD_features.tab
https://downloads.yeastgenome.org/curation/chromosomal_feature/SGD_features.README

===Forming lexica===
*Chromosomal_features file SGD_features.tab contains all entities to link
*Use only those lines in the source file with Column 2 values of ORF and blocked_consensus_sequence
*Create separate files for each entity class based on the SGD Gene Lexicon
*Values in Columns 4 and 5 need to be used for our Symbol for linking - if our Symbol column can only have one value, please create a new entry for each Column 4 and each Column 5 value and store whatever remaining value in our Synonym column

===Gene===
Column mapping 
**our file -> their value (see https://downloads.yeastgenome.org/curation/chromosomal_feature/SGD_features.README)
**ID -> Column 1 Primary SGID
**Symbol -> Column 4 Feature name and Column 5 Standard name  - formatted for gene values
**Synonym -> Remaining Column 4 or 5 value and Column 6 Alias short name (pipe separate multiples)
**Name -> Column 6 Alias long name
**Notes -> Column 8 Secondary SGDID (pipe separate multiples) + Column 2 Feature type

Gene value formatting = all uppercase, in italics

Please make sure these genes these are included
 ARG5,6
 ASP3-1
 ASP3-2
 ASP3-3
 ASP3-4
 BI2
 BI3
 BI4
 IMP2'
 HO
 MRPS12
 MRPS16
 MRPS17
 MRPS18
 MRPS28
 MRPS35
 RPL11A
 RPL11B
 RPL12A
 RPL12B
 RPL13A
 RPL13B
 RPL14A

===Mutant===
Column mapping 
**our file -> their value (see https://downloads.yeastgenome.org/curation/chromosomal_feature/SGD_features.README)
**ID -> Column 1 Primary SGID
**Symbol -> Column 4 Feature name and Column 5 Standard name - reformatted for mutant values 
**Synonym -> Remaining Column 4 or 5 value and Column 6 Alias short name (pipe separate multiples)
**Name -> Column 6 Alias long name
**Notes -> Blank

Mutant value formatting = lowercase gene name; often followed by an arabic number, such as mih1-12 (can regex be used here?); all italicized
Ex. mih1-12 (italics)

===Protein===
Column mapping 
**our file -> their value (see https://downloads.yeastgenome.org/curation/chromosomal_feature/SGD_features.README)
**ID -> Column 1 Primary SGID
**Symbol -> Column 4 Feature name and Column 5 Standard name - reformatted for protein
**Synonym -> Remaining Column 4 or 5 value and Column 6 Alias short name (pipe separate multiples)
**Name -> Column 6 Alias long name
**Notes -> Blank

Protein value formatting = Sentence case, may or may not be followed by lowercase 'p'; not italics<br>
Ex.  Mih1 or Mih1p


==PomBase lexica==

==MGI lexica==

==RGD lexica==

==ZFIN lexica==

==HGNC human (phase II)==

==ChEBI (phase II)==

==AddGene (phase II)==

==Disease (phase II)==
use OMIM? or DO?, link to OMIM? 