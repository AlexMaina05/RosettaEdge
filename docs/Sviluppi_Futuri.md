# Sviluppi Futuri e Roadmap Architetturale (v4.0+)

Avendo completato l'integrazione con Apple HealthKit, la messa in sicurezza multi-profilo (Family Vault), l'estensione ai Widget, i Background Tasks notturni, l'annotazione vettoriale dei PDF e la Companion App per watchOS (in rigoroso rispetto del GDPR Zero-Cloud), le seguenti direttrici rappresentano la roadmap architetturale di RosettaEdge.

---

## 1. Dashboard Olistica Proprietaria (Oltre i limiti di Apple Health)
Apple Salute (HealthKit) limita i propri grafici quantitativi nativi a un set predefinito di metriche (`HKQuantityTypeIdentifier`), escludendo parametri fondamentali della medicina di laboratorio (es. **Creatinina sierica, TSH, FT4, Transaminasi, Ferritina, Emoglobina Glicata**).  
L'obiettivo è espandere l'interfaccia in *Swift Charts* all'interno di RosettaEdge intersecando le serie di Apple Salute con le risorse FHIR R4 archiviate nel Vault locale per offrire al paziente e al medico curante un quadro longitudinale unificato.

---

## 2. Desktop-Class App per iPadOS 17+ (`NavigationSplitView`)
Grazie al supporto nativo di HealthKit introdotto su **iPadOS 17**, il prossimo passo per la UI prevede l'adozione di un layout `NavigationSplitView` per display di grandi dimensioni: la sidebar laterale ospiterà il *Family Vault*, mentre la vista centrale affiancherà il referto PDF originale (`PDFKit`) ai grafici clinici longitudinali.

---

## 3. Estensione Ontologica Globale (SNOMED CT & EHDS)
Affiancare all'attuale dizionario LOINC un indice locale leggero con codifiche **SNOMED CT**, **ICD-10** e supporto per l'*International Patient Summary* (**HL7 FHIR IPS**) previsto dallo Spazio Europeo dei Dati Sanitari (**EHDS**).

---

## 4. Integrazione On-Device Small Language Models & `AppIntents`
Sfruttando modelli compatti quantizzati eseguiti interamente sul Neural Engine locale (`CoreML`) e il framework `AppIntents`, introdurre sintesi divulgative contestuali sui propri parametri di laboratorio senza alcuna connessione verso server cloud esterni.

---

## 5. Esplorazione Architetturale Android (Kotlin / Health Connect)
Studio di fattibilità per una controparte nativa Android focalizzata inizialmente sulla decodifica locale HL7 CDA / FHIR R4 e visualizzazione cifrata dei referti FSE, con successiva integrazione verso **Google Health Connect** nel pieno rispetto del paradigma Zero-Cloud.

---

## 📚 Riferimenti Bibliografici & Monografia Ufficiale

- **Monografia Tecnica Indipendente**: [Scarica il Paper Completo (PDF, 44 Pagine)](https://alexmaina.dev/RosettaEdge/rosettaedge-monografia-tecnica.pdf)
- **Autore**: [Alessandro Mainardi](https://alexmaina.dev/) — Progetto Indipendente Open-Source
- **Identificatori Persistenti**: ORCID [0009-0003-7003-7247](https://orcid.org/0009-0003-7003-7247) · Wikidata [Q141886579](https://www.wikidata.org/wiki/Q141886579) · DOI [10.5281/zenodo.23781231](https://doi.org/10.5281/zenodo.23781231)
- **Portale Ufficiale**: [alexmaina.dev](https://alexmaina.dev/)
