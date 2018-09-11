CS5560 Knowledge Discovery Management

Lab Assignment #1
Lab Submission before September 10th, 2018 (11:59 PM)

Submit a short lab report including screenshots and source code & data to GitHub. Post your GitHub URL through Lab 1 form at https://goo.gl/forms/MP2n7LQGmm2atsZo2 

Name: Vijaya Kumari Yeruva
Student Id: 11

Research topic: Drug Abuse/ Substance Abuse

Dataset:
Collected the 10 unique PubMed abstracts along with the titles related to Drug Abuse. Collected the data using two keywords Drug Abuse and Drug Addiction with the help of given code (Retrive_abstract)

 

Example abstract: The sexual behaviors of 15- to 24-year-olds increase the risk of this population to acquire sexually transmitted infections (STIs). The present study aimed to describe the sexual behavior in the transition to adulthood Brazilian population and its association with STI history.We analyzed cross-sectional data collected from 8562 sexually active women and men who participated in the National Survey of Human Papillomavirus Prevalence (POP-Brazil). This large-scale survey enrolled participants from 26 Brazilian capitals and the Federal District. Professionals from primary care facilities were trained to collect data utilizing a standardized questionnaire with questions on sociodemographic, sexual behavior, and drug use. We constructed a Poisson model with robust variance for both crude and adjusted analysis to investigate the associations between the variables. To adjust the distribution of the sample to the study population, we weighted the measures by the population size in each city and by gender.There were differences in several aspects from sexual behavior between genders. This is the first report regarding sexual behavior in a nationally representative population sample in Brazil. This study provides more valid estimates of sexual behavior and associated STIs, identifying important differences in sexual behavior and identifying predictors for referred STIs among females and males.
Statics:

Abstract #	Title	Word Count	#Words (Verified by WordNet)	#Medical Words (Verified by Bioportal)
1	Sexual behavior across the transition to adulthood and sexually transmitted infections: Findings from the national survey of human papillomavirus prevalence (POP-Brazil).	328	141	15
2	Multidrug-resistance Acinetobacter baumannii pneumonia in a rheumatoid arthritis patient receiving tumor necrosis factor inhibitor: A case report.	39	25	12
3	The impact of major extended donor criteria on graft failure and patient mortality after liver transplantation.	54	29	5
4	Acute Liver Injury Induced by Sitagliptin: Report of Two Cases and Review of Literature.	182	81	11
5	Clinical, Socioeconomic, and Psychosocial Factors Associated with Blood Pressure Control and Adherence: Results from a Multidisciplinary Cardiovascular National Program Providing Universal Coverage in a Developing Country.	19	11	9
6	Improved treatment-retention for patients receiving methadone dosing within the clinic providing physician and other health services (onsite) versus dosing at community (offsite) pharmacies.	50	20	8
7	The duration of intermittent access to preferred sucrose-rich food affects binge-like intake, fat accumulation, and fasting glucose in male rats.	250	124	26
8	Reducing the opioid overdose death toll in North America.	37	13	44
9	Parental Alcohol Use Disorder and Offspring Marital Outcomes.	41	19	12
10	Profiles of recovery from alcohol use disorder at three years following treatment: can the definition of recovery be extended to include high functioning heavy drinkers?	65	30	13



Code snippet to read abstracts and their titles form the xml data:

 

Output:

 












Code snippet to count the no of words in the given abstracts:

 

Output:

 
















Code snippet to count the no of words in the given abstracts that are verified by WordNet:

 

Code snippet to count the no of words in the given abstracts that are verified by Bioportal API:

API Key:
 


















Adding Labels to output file whenever the term is available in the Bioportal API:
  

Output:
 

Challenges Faced:
Most of the times Bioportal API thrown error ‘FileNotFoundException’, as most of the terms are not available in existing API.


Statics for individual abstracts:

Abstract1:
Type	Count	Examples (Even List all words Depending on the Size)
Word Count	328	 
Tokenization	30	referred
Lemmatization	30	referred
POS: Total	30	referred:VBN
POS: Noun	123	District
POS: Verb	32	referred
NER: Total	30	referred
NER: PERSON	1	Poisson
NER: LOCATION	2	District
Triplet	183483	(men,participated in,National Survey,1.0)
WordNet	141	valid: binding,effectual,legal,legitimate,logical,reasonable,reasoned,sensible,sound,unexpired
Medical Words (Verified by Bioportal)	15	Sex Behavior
Sexual
behavior
year
uncharacterized protein YeaR
Increase
Risk of
Risk
Subject Risk
ActMoodRisk
Population
e215. Population
Population Group
population (ecology)
geographic population

Abstract2:
Type	Count	Examples (Even List all words Depending on the Size)
Word Count	39	 
Tokenization	48	infection
Lemmatization	48	infection
POS: Total	48	infection
POS: Noun	16	infection
POS: Verb	5	predisposed
NER: Total	48	infection
NER: PERSON	0	NA
NER: LOCATION	0	NA
Triplet	33286	(Acinetobacter baumannii pneumonia,be,treated,1.0)
WordNet	25	tumor: acanthoma,adipose tumor,angioma,benign tumor,benign tumour,blastocytoma,blastoma,brain tumor,brain tumour,carcinoid
Medical Words (Verified by Bioportal)	12	resistant to
resistant
Antimicrobial Resistance Result
Resistance Process
insensitive toward
Acinetobacter anitratus
Acinetobacter baumannii
Acinetobacter
Neisseriaceae
Acinetobacter, NOS
Pneumonia
lung inflammation

infection	NER	CAUSE_OF_DEATH

Abstract3:

Abstract4:
Abstract5:
Abstract6:
Abstract7:
Abstract8:
Abstract9:
Abstract10:

Code snippet to count the no of Nouns and Verbs in POS tagging & PERSON and LOCATION in NER tagging:

 

Code snippet to count the no of triplets: