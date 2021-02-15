# IMECOS - Immunization impact on emergency visits and health care costs
## Hintergrund
IMECOS ist ein Data Management Projekt mit synthetischen Patientendaten, die durch [Synthea](https://synthetichealth.github.io/synthea/) erzeugt wurden (Walonoski et al. 2017). Nach Sichtung der Quelldaten erfolgten in unterschiedlichen Arbeitsgruppen ([Gruppe A](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung), [Gruppe B](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung)) die Entwicklung von möglichen Fragestellungen. Da in den Quelldaensätzen aller zur Verfügung gestellten Krankheits-Custer Daten zu Impfungen sowie Daten zur Deckung der jeweiligen Krankenversicherung sowie den anfallenden Kosten enthalten waren erfolgten für das IMECOS-Projekt die Formulierung folgender Hypothesen:

   **1. Die Anzahl der Impfungen von Patient*innen korreliert negativ mit der Anzahl von notfallmäßigen Vorstellungen in einem Krankenhaus.**<br>
   **2. Die Kosten für Impfungen werden durch eingesparte Behandlungskosten im Notfallkontext aufgewogen (Impfkosten vs. Kosten der Notfallbehandlung).**<br>
   **3. Geimpfte Patient*innen zeichnen sich durch eine höhere Absicherung der insgesamt anfallenden Gesundheitskosten aus.**


***
# Forschungsergebnisse
## Deskriptive Analysen des Forschungsdatensatzes
Nach Aggregation der Daten aus den einzelnen Erkankungs-Custern erfolgte nach dem [ETL-Protokoll](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenbereinigung-im-ETL-Prozess) die erstllung des Gesamtdatensatzen in der öffentlichen Datenbank. In diesem Datensatz erfolgten zunächst eine deskriptive Analysen:


#### Altersverteilung innerhalb der Studienpopulation
Die Analyse der Altersverteilung innerhalb der Studienpopulation zeigte das Vorhandensein von Patient*innen aller Altersklassen.
<p align="center">
 <img src="https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/AGE_hist.png"/>
    <br>
    <em>Abbildung 1: Verteilung nach Alter innerhalb des Gesamt-Datensatzes nach Fusion der einzelnen Erkrankungs-Cluster.</em>
</p>

***
#### Geschlechtsverteilung innerhalb der Studienpopulation
Die Analyse der Geschlechterverteilung innerhalb der Studienpopulation zeigte eine gleichmäßige Verteilung beider Geschlechter.

<p align="center">
 <img src="https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/GENDER_countplot.png"/>
    <br>
    <em>Abbildung 2: Verteilung nach Geschlecht innerhalb des Gesamtdatensatzes nach Fusion der einzelnen Erkrankungs-Cluster.</em>
</p>

***
#### Anteil der einzelnen Krankheitsdatensets (DATASET_ORIGIN) an der Studienpopulation
Die Analyse der Zusammensetzung des Gesamtdatensatzes nach Herkunft aus den ursprünglichen Datasets zeigte eine annähernde Gleichverteilung der Herkunft.

<p align="center">
 <img src="https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/DATASET_ORIGIN_countplot.png"/>
    <br>
    <em>Abbildung 3: Verteilung nach Herkunft der Datensets innerhalb des Gesamt-Datensatzes nach Fusion der einzelnen Erkrankungs-Cluster.</em>
</p>

***
#### Verteilung der Vorstellungsgründe gesamt (ENCOUNTERCLASS)
Die Analyse des Gesamtdatensatzes auf die enthaltenen Vorstellungsgründe von Patient*innen in Krankenhäusern zeigte hauptsächliche elektive ('wellness') Vorstellungen.
<p align="center">
 <img src="https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/ENCOUNTERCLASS_countplot.png"/>
    <br>
    <em>Abbildung 4: Verteilung nach Vorstellungsgründen innerhalb des Gesamt-Datensatzes nach Fusion der einzelnen Erkrankungs-Cluster.</em>
</p>

***
#### Verteilung der Vorstellungsgründe (ENCOUNTERCLASS) nach Datenherkunft (DATASET_Origin)
Die Analyse der der Quelldatensets zeigte, dass 'wellness' in allen Sets gleichermaßen der Hauptvorstellungsgrund ist.
<p align="center">
 <img src="https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/ENCOUNTERCLASS_by_disease.png"/>
    <br>
    <em>Abbildung 5: Verteilung nach Vorstellungsgründen innerhalb der einzelnen Quelldatensets.</em>
</p>

***
#### Verteilung der Impfungen auf Vorstellungsgründe (ENCOUNTERCLASS) und Datenherkunft (DATASET_Origin)
Die meisten Impfungen werden bei 'wellness'-Aufenthalten vorgenommen.
<p align="center">
 <img src="https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/Immunizations_during_ENCOUNTERCLASS_by_disease.png"/>
    <br>
    <em>Abbildung 6: Verteilung der Impfungen auf Vorstellungsgründe innerhalb der einzelnen Quelldatensets.</em>
</p>

***

## Hypothese 1
_Die Anzahl der Impfungen von Patient*innen korreliert negativ mit der Anzahl von notfallmäßigen Vorstellungen in einem Krankenhaus._

Es erfolgte zunächst die Untersuchung auf Korrelationen zwischen den sozioökonomischen Parametern und Impfungen. Lediglich die Datenpunkte _Kostendeckung_('COV_EXP_RATIO') und _Imfpungen_ ('immunizations') zeigten hier eine positive Korrelation. Relevante Korrelationen zwischen den übrigen Parametern konnten wir nicht feststellen. Nach Ausschluss von NULL-Werten innerhalb der Angaben zum Famililenstand ('marital_code') zeigte sich die [Korrelation](https://colab.research.google.com/github/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb#scrollTo=HucvWke7NNzA&line=5&uniqifier=1) allerdings nochmals schwächer.

<p align="center">
 <img src="https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/Hyp1_immunization_count_correlation.png"/>
    <br>
    <em>Abbildung 7: Korrelationsmatrix zwischen sozioökonomischen Parametern und Impfungen.</em>
</p>

***
Zur weiteren Evaluation dieses Effekts erfolgte die Einteilung der erfolgten Impfungen in zahlenmäßig gleich verteilte Impfgruppen (sog. 'bins'). Die Häufigkeitsverteilung der Patient*innen in die fünf _bins_ zeig Abb 8. Diese Maßnahme war notwendig, um eine Clusterbildung als Vorbereitung auf den _machine learning_-Algorithmus (ML) vorzunehmen.
<p align="center">
 <img src="https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/imm_group_distribution.png"/>
    <br>
    <em>Abbildung 8: Patient*innen-Verteilung in 5 artifizielle "Impfgruppen" ('bins') als Vorbereitung für den _machine learning_-Algorithmus.</em>
</p>

***
Es erfolgte anschließend die Eingabe der nun numerisch codierten sozioökonomischen Parameter in ein ML-Tool, zur Evaluation eines möglichen Vorhersage-Algorithmus. Die 'Ziele' des entstehenden Entscheidungsbaumes sind die zuvor festgelegten Impfgruppen. Mit einer Vorsage-Präzision von 0,5 konnte folgender [Entscheidungsbaum](https://raw.githubusercontent.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/main/img/plots/ML_tree_hyp_1.png) anhand des Familienstandes und der Deckung der Gesundheitsausgaben die Einteilung in verschiedene Impfkategorien vorhersagen. 

<p align="center">
 <img src="https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/ML_tree_hyp_1.png"/>
    <br>
    <em>Abbildung 9: ML-Entscheidungsbaum zur Vorhersage von Impfkategorien anhand sozioökonomischer Parameter. Es zeigten sich hier die Werte für die Kostendeckung ('COV_EXP_RATIO') sowie der Familienstand ('marital_code') als geeignete Vorhersageparameter.</em>
</p>

--> Mithilfe der Kostendeckung ist eine Vorhersage zur Verortung in einer Immunisierungskategorie möglich

--> Die Anzahl der Impfungen korreliert **NICHT** mit der Anzahl notfallmäßiger Vorstellungen in einem Krankenhaus.

***

## Hypothese 2
_Die Kosten für Impfungen werden durch eingesparte Behandlungskosten im Notfallkontext aufgewogen (Impfkosten vs. Kosten der Notfallbehandlung)._

-->Diese Frage ist aktuell unbearbeitet<--

***

## Hypothese 3
_Geimpfte Patienten zeichnen sich durch eine höhere Absicherung der insgesamt anfallenden Gesundheitskosten aus._

#### Verteilung der Absicherung der anfallenden Gesundheitskosten (COV_EXP_RATIO) nach Erkrankungen
In allen Erkrankungsdatensets findet sich eine ähnliche Verteilung der Absicherung von Gesundheitskosten. Diese stellt sich in einem Range von 0% bis etwas über 40% dar. Die Anzahl der Patienten mit einer bestimmten COV_EXP_RATIO ist pro Erkrankungsdatenset auf maximal 500 Patienten begrenzt, es so aussieht, als würden bestimmte sehr geringe COV_EXP_RATIOs über die verschiedenen Erkrankungen hinweg vielen Patienten zugeordnet werden können. Klare Peaks zeigen sich bei den Krankheitsdatensets Asthma, Lungenkrebs, Dermatitis, und Darmkrebs.
<p align="center">
 <img src="https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/COV_EXP_distribution_by_disease.png"/>
    <br>
    <em>Abbildung 10: Verteilung der Kostendeckung innerhalb der Quelldatensets.</em>
</p>

***
Insgesamt zeigte sich eine eher geringe Deckung der anfallenden Gesundheitskosten über alle Quelldatensets.
<p align="center">
 <img src="https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/COV_EXP_distribution_stacked.png"/>
    <br>
    <em>Abbildung 11: Verteilung der Kostendeckung innerhalb der Quelldatensets als gruppierte Darstellung.</em>
</p>

Im Überblick der Verteilung in allen Erkrankungsdatensets zusammen zeigt sich ein klarer Peak von etwa 1150 Patienten im Bereich einer COV_EXP_RATIO nahe 0%. Im Bereich höherer COV_EXP_RATIO befinden sind einzelne Patienten, teilweise auch in Gruppen, deren Anzahl ist vergleichsweise gering.

Um ein klareres Bild des Einflusses von Impfungen auf die Absicherung der Gesundheitskosten zu zeichnen, wurde es als sinnvoll erachtet, die COV_EXP_RATIO in Gruppen mit je gleicher Anzahl von Patienten zu teilen und so eine Gleichverteilung dieser Variable zu erhalten.
Hierzu wurde ein Diskretisierungsalgorithmus (Sci-Kit Learn KBinsDiscretizer) angewandt.
Dieser teilte die Patienten auf folgende Gruppen auf:

Gruppe | COV_EXP_RATIO Grenzwert
----- | -----
0 | 0,00272109
1 | 0,00345732
2 | 0,00903668
3 | 0,40633803  

Zur Veranschaulichung der Fuktion `immunizations -> COV_EXP_RATIO` wurde hiernach ein JointGrid (Seaborn) gewählt. Außerdem wurde zu jeder Achse ein Histogramm geplottet, um den Effekt des Diskretisierungsalgorithmus noch einmal zu verdeutlichen. Der zunächst beobachtete Umstand, dass in bestimmten Datensets klare Peaks bei der COV_EXP_RATIO bestehen, hatte auf den Plot nach Algorithmusanwendung wenig Einfluss. Eine Analyse mit einem Datensubset, welches ausschließlich die Krankheitsdatensets Metabolisches Syndrom, COVID-19, Brustkrebs und Allergie enthielt, führte zu keinem anderen Verteilungsmuster (Daten nicht gezeigt). 
<p align="center">
 <img src="https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/immunizations_x_COV_EXP_RATIO_binned.png"/>
    <br>
    <em>Abbildung 12: Joint Grid zur Veranschaulichung der Verteilung zwischen Anzahl der Impfungen und der Kostendeckungs-Gruppen sowie der entsprechenden Gruppengröße.</em>
</p>


--> Es ist eine Tendenz ersichtlich, dass Patienten, die mehr geimpft sind, auf eine bessere Absicherung der Gesundheitskosten haben
--> Für weitergehende Analysen wäre es notwendig, mehr Daten von Patienten mit einer höheren Absicherung zu acquirieren, um die Hypothese überprüfen zu können.
