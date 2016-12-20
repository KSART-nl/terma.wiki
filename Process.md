A "Contributed Term" is a starting point for Terma. A "Term" belongs to one ore more "Expressions". The following Expressions exist, see corresponding Term-examples: [Bedrijf](https://www.youtube.com/watch?v=H5MfFA0OpIw), [Discipline](https://www.youtube.com/watch?v=xpAR-1e2kpM), Exposure, [Functie](https://www.youtube.com/watch?v=wlvOxT2mWlk), [Materiaal](https://www.youtube.com/watch?v=ECdX8_VUuLo), Methode, Proces, [Resultaat](https://www.youtube.com/watch?v=3yZd_QlXH1Y), Stijl, [Stroming](https://www.youtube.com/watch?v=4ZW6ty6iHf0) and [Techniek](https://www.youtube.com/watch?v=CbKcoA9MRHA).

The desired ortography of each Expression can be, sometimes based on the Lemma:

| Expressions | Desired orthography |
|---|---|
| Discipline | -kunst |
| Techniek | Infinitive |
| Methode, Materiaal, Proces, Exposure, Bedrijf | Singular |
| Stroming | -isme |
| Functie | Male singular |
| Stijl | Stellend |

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
The desired POS-labels are Adj, N and V.

#Classify
Classification will be done primitivly and presumably.
Primitivly means looking at the text pattern, and Presumably means using the POS-label for classifying the term to a certain Expression.

| POS-label  | Flexion | Implications of Expression |
|---|---|---|
| Adj | Adjectiva| Stijl |
| N | Genera | Functie |
| N | Nomina | Bedrijf, Functie, Exposure, Materiaal,Discipline, Resultaat, Methode, Proces |
| V | Verba | Techniek, Methode, Proces |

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