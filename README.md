# IndicBertology

This repository contains code and data that we introduce in our paper: *IndicSentEval: How effectively do multilingual Transformer Models encode Linguistic Properties for Indic Languages?*

## Codebase
- Guidelines for the project and SSF Format that are used and discussed in the paper can also be found in *guidelines* folder of our repository.
 - *src* folder has the code for reproducing the experiments, and also the data that we have created. The folder contains seperate subfolders for probing and perturbation experiments.
- There are also several utility scripts that we have used in preprocessing, getting sentence representations and to extract data from the SSF format. These can be found in *utils* folder.
- *utils/ssfAPI.py* is used to parse SSF Formatted data accuractely.

## Probing Tasks
Probing Tasks | Number of Classes
--- | ---
Sentence Length | 8
Subject Number | 2
Object Number | 2
Tree Depth | 5
Word Content | *var*
Bigram Shift | 2
Gender | 4
Number | 3
Person | 7

## Examples of each classes(Hindi)
### Subject Number
Type | Example
--- | ---
sg | वैश्विक रूप से यह संक्रमण उन जगहों पर अधिक आम है जहां पर रोग - प्रतिरोधकता कम है । 
pl | सामान्य लोगों में से आधे लोगों में ये छोटे जीव नींद के दौरान प्रवेश करते हैं ।

### Object Number
Type | Example
--- | ---
sg | उस वक्त के अंगरेज शासक लार्ड डलहौजी के नाम पर इसका नाम ’ डलहौजी ’ रख दिया गया ।
pl | अगस्त के बाद गर्म कपड़े साथ रखें ।

### Bigram Shift
Type | Example
--- | ---
0 | पंजपुला एक सैरगाह है ।
1 | गर्मियों में ठंडी सड़क को सब लुभाती है ।

### Gender 
Type | Example
--- | ---
any | पंजपुला एक सैरगाह है ।
m | पहले चश्मे में इतना पानी होता था कि 7 धाराएँ बनती थीं ।
f | आज चश्मे में से एक धारा निकलती है ।

### Number 
Type | Example
--- | ---
sg | डलहौजी में भीड़भाड़ के स्थान पर शांत माहौल है ।
pl | लंबी छुट्टियाँ गुजारने वाले एकांतपसंद लोग डलहौजी बड़ी संख्या में आते हैं ।
any | सामान्य स्वेटर व शाल हर मौसम में चाहिए ।

### Person
Type | Example
--- | ---
1 | हम पूरी तरह तैयार होकर नहीं जाते ।
1h | हम क्या सबसे झगड़ा करती फिरती हैं का ?
2 | चना दाल को दो घंटे पहले पानी में भिगो दें ।
2h | अगस्त के बाद गर्म कपड़े साथ रखें ।
3 | पंजपुला एक सैरगाह है ।
3h | सुभाष चंद्र बोस कुछ दिन यहाँ आ कर रहे थे ।
any | कभी पंजपुला से धर्मशाला की ओर एक पैदल मार्ग जाता था ।

## Perturbations
Type | 
--- | 
Append Irrelevant
DropAll
DropAllNouns
DropAllVerbs
DropFirst
DropLast
DropFirstLast
DropRandomNoun
DropRandomVerb
KeepBoth
KeepOnlyNoun
KeepOnlyVerb
Shuffle

### Word Content Number of Mid-Frequency Words
Language | Size
--- | ---
hindi | 781
telugu | 34
marathi | 626
malayalam | 188
kannada | 416
urdu | 153

