# CS5560 Knowledge Discovery Management

## Lab Assignment #1

## Lab Submission before September 10th, 2018 (11:59 PM)

Submit a short lab report including screenshots and source code & data to GitHub. Post your GitHub URL through the Lab1 form at https://goo.gl/forms/MP2n7LQGmm2atsZo2 

**Name: Vijaya Kumari Yeruva**

**Student Id: 11**

**Research topic: Drug Abuse/ Substance Abuse**

**[Dataset:](https://github.com/VIJAYAYERUVA/CS5560-KDM/tree/master/LABS/LAB1/SourceCode/Dataset)**

Collected the 10 unique PubMed abstracts along with the titles related to Drug Abuse. Collected the data using two keywords Drug Abuse and Drug Addiction with the help of given code (Retrive_abstract)

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/LAB1.JPG)

**Example abstract:** 
_The sexual behaviors of 15- to 24-year-olds increase the risk of this population to acquire sexually transmitted infections (STIs). The present study aimed to describe the sexual behavior in the transition to adulthood Brazilian population and its association with STI history. We analyzed cross-sectional data collected from 8562 sexually active women and men who participated in the National Survey of Human Papillomavirus Prevalence (POP-Brazil). This large-scale survey enrolled participants from 26 Brazilian capitals and the Federal District. Professionals from primary care facilities were trained to collect data utilizing a standardized questionnaire with questions on sociodemographic, sexual behavior, and drug use. We constructed a Poisson model with robust variance for both crude and adjusted analysis to investigate the associations between the variables. To adjust the distribution of the sample to the study population, we weighted the measures by the population size in each city and by gender. There were differences in several aspects from sexual behavior between genders. This is the first report regarding sexual behavior in a nationally representative population sample in Brazil. This study provides more valid estimates of sexual behavior and associated STIs, identifying important differences in sexual behavior and identifying predictors for referred STIs among females and males._

### Statics:

![All](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/All.JPG)

**Code snippet to read abstracts and their titles form the XML data:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/LAB2.JPG)

**Output:**

![output](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/LAB8.JPG)

**Code snippet to count the no of words in the given abstracts:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/LAB3.JPG)

**Output:**

![output](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/LAB9.JPG)

**Code snippet to count the no of words in the given abstracts that are verified by WordNet:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/LAB4.jpg)

**Code snippet to count the no of words in the given abstracts that are verified by Bioportal API:**

_API Key:_

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/LAB5.JPG)

_Adding Labels to output file whenever the term is available in the Bioportal API:_

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/LAB6.jpg)

**Output:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/LAB7.jpg)

**Challenges Faced:**

_Most of the times Bioportal API thrown an error ‘FileNotFoundException’, as most of the terms are not available in existing API._

# Statics for individual abstracts:

**Abstract1:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/AB1.JPG)

**Abstract2:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/AB2.JPG)

**Abstract3:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/AB3.JPG)

**Abstract4:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/AB4.JPG)

**Abstract5:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/AB5.JPG)

**Abstract6:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/AB6.JPG)

**Abstract7:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/AB7.JPG)

**Abstract8:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/AB8.JPG)

**Abstract9:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/AB9.JPG)

**Abstract10:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/AB10.JPG)

**Code snippet to count the no of Nouns and Verbs in POS tagging & PERSON and LOCATION in NER tagging:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/LAB10.jpg)

**Code snippet to count the no of triplets:**

![Abstracts](https://github.com/VIJAYAYERUVA/CS5560-KDM/blob/master/LABS/LAB1/Documentation/LAB11.jpg)