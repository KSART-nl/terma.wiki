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

|                                                                                                                                                                                                                                       | 
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| Flexie onderdeel;Kunstuiting invullingen                                                                                                                                                                                              | 
| Adjectiva;1. stellende trap| 2) verbogen stellende trap| 3) s-vorm| 4) vergrotende trap| 5) verbogen vergrotende trap| 6) overtreffende trap| 7) verbogen overtreffende trap                                                          | 
| ;Duur: possitive degree| Dure: positive adjective degree|                                                                                                                                                                             | 
| ;Duurder: comparative degree| Duurdere: comparative adjective degree|                                                                                                                                                                 | 
| ;Duurste: superlative degree                                                                                                                                                                                                          | 
| Genera;1) mannelijk enkelvoudsvorm| 2) mannelijk enkelvoudsvorm met verkleinwoord|                                                                                                                                                    | 
| ;3) mannelijk meervoudsvorm| 4) mannelijk meervoudsvorm met verkleinwoord|                                                                                                                                                            | 
| ;5) vrouwelijk enkelvoudsvorm| 6) vrouwelijk enkelvoudsvorm met verkleinwoord|                                                                                                                                                        | 
| ;7) vrouwelijk meervoudsvorm| 8) vrouwelijk meervoudsvorm met verkleinwoord                                                                                                                                                           | 
| Nomina;1) enkelvoudsvorm| 2) enkelvoudsvorm met verkleinwoord|                                                                                                                                                                        | 
| ;3) meervoudsvorm| 4) meervoudsvorm met verkleinwoord                                                                                                                                                                                 | 
| Perioda;1) begin periode| 2) uitvinder                                                                                                                                                                                                | 
| Verba;Unieke waarden van vervoeging| volgens experiment: 1) verleden deelwoord| 2) verleden tijd enkelvoud| 3) verleden tijd meervoud| 4) tegenwoordige tijd enkelvoud 1p| 5) tegenwoordige tijd enkelvoud 2p| verleden tijd meervoud | 
| ;Engelse naamgeving: past particle| past singular| past plural| present singular first| present singular second| present plural                                                                                                       | 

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