## Datenschutz-Folgenabschätzung 

**IMECOS - Immunization impact on emergency visits and health care costs**

### Kurzbeschreibung des Projektes (Zweckbestimmung)
IMECOS Verarbeitet synthetische Patientendaten im Rahmen des Kurses [Datenmanagement und Archivierung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html). Die Verarbeitung dient dem Zweck des Erlernens organisatorischer und technischer Fertigkeiten im Bereich medizinischer Datenverarbeitung im Rahmen wissenschaftlicher Fragestellungen. Die Patientendaten dieses Kurses wurden maschinell erzeugt, die Erkrankungen und alle betroffenen Personen sind frei erfunden. Jegliche Ähnlichkeit mit lebenden oder realen Personen wären rein zufällig.

***


### Systematische Beschreibung der geplanten Verarbeitungsvorgänge und der Zwecke der Verarbeitung 
_ggf. einschließlich der von dem Verantwortlichen verfolgten berechtigten Interessen- z. B. Prüfung der Regelbeispiele des Art. 35 Abs. 3 DS-GVO_ <br>

a)      _Dient die Verarbeitung der Bewertung konkreter Persönlichkeitsaspekte zur Vorbereitung von Entscheidungen, die natürliche Personen erheblich beeinträchtigen können?_ (Bejahendenfalls: DSFA notwendig.)<br>
#### -->**nicht zutreffend**<br>

b)      _Werden umfangreich personenbezogene Daten verarbeitet, aus denen sich die rassische oder ethnische Herkunft, politische Meinungen, religiöse oder weltanschauliche Überzeugungen, Gewerkschaftszugehörig­keiten, genetische Informationen oder biometrische Daten zur eindeutigen Identifizierung einer natürlichen Person, Gesundheitsdaten oder Daten zum Sexualleben oder sexuellen Orientierung, strafrechtliche Verurteilungen, Straftaten oder damit zusammenhängende Sicherungs­maßregeln ergeben?_ (Bejahendenfalls: DSFA notwendig.)<br>
#### -->**zutreffend**

***


### Personenbezogene Daten

#### Welche Personenbezogene Daten werden erfasst?
Die Inhalte der Patientenbezogenen Daten sind in den Tabellen unter [Quelldatenmodell](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell) aufgeführt. Exemplarisch sind hier Patientendaten zu Name, Geburtsdatum, Adresse, Krankenversicherung sowie Gesundheitsdaten und ethnische Daten enthalten. Nicht enthalten sind Passwörter, Religionszugehörigkeit, Partei- und Gewerkschaftszugehörigkeit, Daten aus dem Sexualleben oder Straffälligkeiten.

#### Gibt es eine Anonymisierung/ Pseudonymisierung/ Verschlüsselung der Daten?
Im Extraktionsschritt des [ETL-Prozess](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenbereinigung-im-ETL-Prozess) erfolgt zunächst eine weitgehende Anonymisierung der synthetischen Daten, da unmittelbar identifizierende Attribute wie Name, Adresse etc. nicht aus der Quelldatenbank extrahiert werden. Die PATIENT_Id (vgl. [Quelldatenmodell] https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell)) wird im Transformationsschritt mithilfe des cape_privacy Packages ([Cape Privacy, Inc.](https://docs.capeprivacy.com/)) pseudonymisiert. Die Pseudonymisierung ist nicht umkehrbar.

Das zum Abschluss des ETL-Prozess erzeugte Data Warehouse enthält noch demografische Patientendaten wie Geschlecht, Ethnie und Geburtsdatum. Da keine näheren Angaben zur Stichprobe der Patienten (behandelndes Krankenhaus etc.) übernommen werden, ist ein Rückschluss auf die Patientenidentifikation nur unter größtem Aufwand möglich, weswegen letztendlich vollständig pseudonymisierte Patientendaten entstehen.

#### Wer hat Zugriffe?
Der Zugriff auf die Quelldaten ist auch aus urheberrechtlichen Gründen nur für folgende Projektmitarbeitende möglich:
* Leonard Knegendorf
* Carmen Haubold
* Felix Hans<br>

Das Data-Warhouse, welches die aggregierten Daten nach der Durchführung der [ETL-Jobs](https://colab.research.google.com/github/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb#scrollTo=el3H6kpDOfoS&line=1&uniqifier=1) enthält ist über [Google Drive](https://drive.google.com/drive/folders/0ANUwIgMQbJv4Uk9PVA) öffentlich zugänglich.

***

### Risiken 

#### Mögliches Risiko 
Da hier lediglich zu Ausbildungszwecken synthetische Patientendaten verarbeitet werden besteht aus den Analyse-Ergebnissen keinerlei Möglichkeit zur Ableitung von Diagnose- oder Therapieempfehlungen für reale Patient*innen. Die Ergebnisse entsprechen nicht tatsächlichen Messwerten oder Erkrankungen und dürfen nicht in Auswertungen von realen Populationsdaten einbezogen werden. Für entsprechenden missbräuchlichen Gebrauch unserer Daten und Analysen wird keine Haftung übernommen.

#### Datenverlust 
Datenverlust im Bereich der Quelldaten führt zur Dysfunktionalität der SQL-Statements und fehlender Auswertebarkeit im Bereich der Analysen. Da hier ein reines Forschungsprojekt zu Ausbildungszwecken durchgeführt wird und keine nachgelagerten Systeme oder Prozesse in Abhängigkeit stehen besteht durch Datenverlust nur das o.g. Minimalrisiko.

#### Datenmissbrauch
Die synthetische Natur der Quelldaten ermöglicht keinerlei Missbrauch der hier verwendeten Daten.

#### Missbrauch durch Kombination mit Zusatzwissen von Dritten
Auch mit Zusatzwissen bestehen keine Rückverfolgbarkeit zu realen Personen oder Patient*innen.

#### anderes Risiko:
Nach Abschluss der Moduls [_Biomedizinische Informatik und Data Science_](https://www.master-bids.hs-mannheim.de/) erfolgt kein Update und keine weitere Überprüfung der hier dokumentierten Codes. Für mögliche Kontamination mit Malware oder Schadsoftware kann daher keine Haftung übernommen werden. Die Ausführung der Codes erfolgt auf eigenes Risiko.

#### Grad des Risikos laut [Risikoanalyse](https://www.lda.bayern.de/de/thema_dsfa.html))
**Geringes Risiko**

Ein geringes Risiko bedeutet, dass weder die mögliche Schwere des Schadens für den Betroffenen noch die Eintrittswahrscheinlichkeit hoch sind und in Kombination weder mittel noch hoch. Bei einem geringen Risiko ergeben sich in der DS-GVO für den Verantwortlichen gewisse Ausnahmen verschiedener Verpflichtungen, so dass manche Maßnahmen nicht durchgeführt werden müssen:
* Bei einer Datenschutzverletzung ohne Risiko (z. B. harmloser Fehlversand innerhalb einer Organisation) muss die Datenschutzaufsichtsbehörde nicht informiert werden.
* Ein Verzeichnis der Verarbeitungstätigkeiten ist (unter Berücksichtigung anderer Faktoren wie z. B. unregelmäßige Verarbeitung) bei geringem Risiko nicht zu erstellen.

***

#### Schutzmaßnahmen 
Es sind keine weiteren Schutzmaßnahmen erforderlich.

