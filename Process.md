A "contributed term" is a starting point for Terma.
The fases of Terma are the following:

#Ortography
Ortography will be checked, where the term needs to have lowerchars and only needs to have characters from a certain alphabet. The alphabet is a subset of UTF-8:
```
abcdefghijklmnopqrstuvwxyz
àáâãäåāăąçćĉċčďđèéêëēĕėęěĝğġģĥħìíîïĩīĭıįĵķĺļľŀłñńņňŋòóôöõøōŏőŕŗřśŝşšţťŧùúûüũůūŭűųŵýÿŷźżžæœĳß
'-0123456789
```
#PosTagging
PosTagging will be done using LaMachine/Frog.
The XML/Folia-output will be processed using XPATH.

#Classify
Classification will be done primitivly and presumably.
Primitivly means looking at the text pattern, and Presumably means using the POS-label for classifying the term to a certain Expression.

#Flexion
Flexion will be collected from languages platforms.
The flexion that is required is: Adjectiva, Genera, Nomina and Verba.

#Definition
Definition will be collected from Definition platforms.

#Context
Context will be extracted from the Definition.

#Kunstgehalt
Kunstgehalt will be calculated from the amount of results from Search engines.
A search engine with a API that can be used is Bing.

#Content
Content will be collected from free stock photo platforms with a API.
Platforms that can be used are: Pixabay and Morguefile.

#Association
Associations will be mined with the Apriori algorithm from Wikipedia pages related to the term.