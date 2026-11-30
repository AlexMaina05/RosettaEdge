# ⚕️ RosettaEdge 
**Il ponte mobile edge on-device tra il Fascicolo Sanitario Elettronico (FSE) e Apple Health.**

**Autore:** [Alessandro Mainardi](https://alexmaina.dev/) · **ORCID:** [0009-0003-7003-7247](https://orcid.org/0009-0003-7003-7247) · **Wikidata:** [Q141886579](https://www.wikidata.org/wiki/Q141886579) · **DOI:** [10.5281/zenodo.23781231](https://doi.org/10.5281/zenodo.23781231) · **Target:** iOS 17.0+ / watchOS 10.0+ (Swift 5.10) · **Architettura:** Zero-Cloud · **Licenza:** Codice [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html) · Docs/Paper [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

> **RosettaEdge** non è un semplice lettore PDF; è una *pipeline invisibile e sicura* progettata per restituire ai pazienti il controllo sui propri dati medici. Sviluppata interamente in Swift (nativa), estrae i referti complessi (FSE 2.0) e li traduce in serie storiche interattive tra Apple Salute e il Vault FHIR R4 locale, senza che un singolo byte abbandoni il tuo iPhone.

---

## 📖 Indice
- [Documentazione di Progetto & Monografia](#-documentazione-di-progetto--monografia)
- [Il Problema & La Soluzione](#-il-problema--la-soluzione)
- [Come Funziona (User Journey)](#-come-funziona-user-journey)
- [Modello di Business (Freemium Etico)](#-modello-di-business-freemium-etico)
- [Compilazione & Sviluppo (XcodeGen)](#-compilazione--sviluppo-xcodegen)
- [Testing, Accessibilità (A11y) & Modularità](#-testing-accessibilità-a11y--modularità)
- [Privacy & GDPR Compliance](#-privacy--gdpr-compliance)
- [Metriche Cliniche Supportate](#-metriche-cliniche-supportate-doppio-binario-semantico)
- [Autore & Attribuzione](#-autore--attribuzione)

---

## 📚 Documentazione di Progetto & Monografia

Oltre al presente README e alla [Homepage Interattiva](https://alexmaina.dev/RosettaEdge/), il progetto include una monografia tecnica indipendente e documentazione tecnica strutturata:

- 📄 [**Monografia Tecnica Ufficiale (PDF, 44 Pagine)**](https://alexmaina.dev/RosettaEdge/rosettaedge-monografia-tecnica.pdf): Trattato formale in LaTeX redatto da Alessandro Mainardi. Include specifiche matematiche, modello di minaccia STRIDE, validazione dell'Identity Firewall (D.M. 23/12/1976 + Jaro-Winkler), benchmark sperimentali su iPhone 15 Pro / iPhone 13 e appendici ontologiche LOINC complete. DOI: [10.5281/zenodo.23781231](https://doi.org/10.5281/zenodo.23781231).
- 🏛️ [**Analisi dello Stato dell'Arte**](https://alexmaina.dev/RosettaEdge/doc/#/Stato_dell_Arte): Analisi del panorama italiano (FSE 2.0, HL7 CDA R2, standard regionali Emilia-Romagna/Lombardia/Veneto) e internazionale (FHIR R4).
- ⚙️ [**Technical Design Document (TDD)**](https://alexmaina.dev/RosettaEdge/doc/#/tdd): Il cuore ingegneristico (modello Producer-Consumer, schema SwiftData `@ModelActor`, crittografia Secure Enclave, Swift Concurrency).
- 🚀 [**Sviluppi Futuri e Roadmap**](https://alexmaina.dev/RosettaEdge/doc/#/Sviluppi_Futuri): Vision evolutiva (v4.0+), inclusi Small Language Models (SLM) on-device con CoreML ed European Health Data Space (EHDS).
- 🔒 [**Valutazione d'Impatto DPIA**](https://alexmaina.dev/RosettaEdge/doc/#/DPIA) & [**Informativa Privacy**](https://alexmaina.dev/RosettaEdge/doc/#/PRIVACY_POLICY): Conformità rigorosa al GDPR Art. 9 ed esenzione Art. 2(2)(c).
- 📖 [**Manuale Utente Operativo**](https://alexmaina.dev/RosettaEdge/doc/#/GUIDA_UTENTE): Istruzioni passo-passo per l'acquisizione, la condivisione e la revisione Human-in-the-Loop.

---

## 🎯 Il Problema & La Soluzione

**Il Problema:**  
In Italia, l'esito di un esame diagnostico o di laboratorio viene caricato sul Fascicolo Sanitario Elettronico come file PDF. Sepolto all'interno di quel documento si trova un payload **HL7 CDA R2 XML** — uno standard clinicamente accurato ma virtualmente illeggibile per la tecnologia consumer. Se desideri tracciare glicemia, pressione o profilo lipidico negli ultimi 5 anni, sei costretto ad aprire decine di PDF e annotare i numeri manualmente.

**La Soluzione:**  
Abbiamo costruito un motore di transcodifica *on-device* a **Doppio Binario Semantico**. **RosettaEdge** intercetta il PDF tramite l'Estensione di Condivisione nativa di iOS, estrapola il payload XML, inietta nativamente i segni vitali e la glicemia in **Apple HealthKit** (`HKQuantitySample`) e archivia gli esami di chimica clinica (colesterolo, trigliceridi, elettroliti, creatinina) nel vault locale cifrato SwiftData come risorse **HL7 FHIR R4**.

---

## ⚙️ Come Funziona (User Journey)

1. **Scarica**: L'utente scarica un referto (PDF/XML) dal portale FSE (o via email/File).
2. **Condividi**: Senza uscire da Safari o Mail, l'utente preme "Condividi" e seleziona "RosettaEdge" dal menu di condivisione di sistema.
3. **Elabora (Producer-Consumer)**: La *Share Extension* deposita in sicurezza il file nella coda cifrata dell'App Group. All'apertura o tramite `BGTaskScheduler`, l'app esegue il parsing XML in streaming e l'Identity Firewall.
4. **Visualizza**: I parametri vitali e la glicemia si sincronizzano con Apple Salute e **watchOS Companion**, mentre il pannello ematochimico completo viene tracciato nei grafici interattivi del Vault FHIR R4 locale.

---

## 💎 Modello di Business (Freemium Etico)

L'applicazione abbraccia un modello etico e trasparente (Zero-Ads, Zero-Data-Selling):
- **Core Gratuito**: Importazione illimitata di referti personali sincronizzati in Apple Salute e nel Vault personale.
- **RosettaEdge PRO**: Sblocca il *Family Vault*, permettendo l'archiviazione separata di referti appartenenti a familiari (figli minori, genitori anziani) sul dispositivo con isolamento crittografico Face ID.

---

## 🚀 Compilazione & Sviluppo (XcodeGen)

Il progetto utilizza **Swift Package Manager** (SPM) e **XcodeGen** per generare deterministicamente il progetto Xcode senza tracciare file `.xcodeproj` monolitici:

```bash
brew install xcodegen
xcodegen generate
open RosettaEdge.xcodeproj
```

---

## 🧪 Testing, Accessibilità (A11y) & Modularità

- **Accessibilità Totale (VoiceOver)**: Le View SwiftUI (`ObservationRowView`) traducono serie storiche e sparkline cliniche in sintesi vocali chiare per ipovedenti.
- **Unit Testing (100% Coverage sul Core)**: Suite TDD a 5 livelli (`Tier1`–`Tier4` + `ValidationGateTests`) per validare mapping LOINC, conversioni UCUM, Identity Firewall e trend CDS.
- **Esattezza Dati OCR (Human-in-the-Loop)**: L'estrazione Vision su PDF raster non scrive mai automaticamente in Apple Salute, ma richiede conferma visiva esplicita dell'utente.
- **Keychain & Diritto all'Oblio**: Il Codice Fiscale è isolato in `Keychain` (Secure Enclave) e la cancellazione (`.onDelete`) rimuove fisicamente i dati sia da SwiftData sia da HealthKit (`deleteObject`).

---

## 🛡️ Privacy & GDPR Compliance

- 🚫 **Zero-Cloud Guarantee**: Nessuno stack di rete nella business logic (`URLSession` assente, `cloudKitDatabase: .none`). Tutta l'elaborazione avviene sul SoC locale.
- 🛡️ **Biometric Security (FaceID/TouchID)**: Oscuramento automatico nel Task Switcher (**Privacy Screen Blur**) e sblocco biometrico tramite `LocalAuthentication`.
- 🔐 **Crittografia Data at Rest**: Vault SwiftData cifrato con `NSFileProtectionComplete` (Classe A) e coda IPC temporanea protetta con `NSFileProtectionCompleteUntilFirstUserAuthentication`.
- 🧹 **Cleanup Atomico**: Rimozione immediata (`defer`) dei file temporanei nella coda IPC subito dopo l'ingestione.

---

## 📊 Metriche Cliniche Supportate (Doppio Binario Semantico)

| Categoria | Nome Parametro | LOINC (Esempi) | Target Storage (Doppio Binario) |
|-----------|----------------|----------------|---------------------------------|
| 🩸 **Metabolismo** | Glicemia / Glucosio | `2345-7` (`mg/dL`), `15074-8` (`mmol/L`) | `HKQuantityType (.bloodGlucose)` |
| 🫀 **Cardiologia** | Pressione, Battito, HRV, VO2 Max | `8480-6`, `80404-7` | `HKQuantityType (.bloodPressureSystolic, .heartRateVariabilitySDNN)` |
| 🧬 **Profilo Lipidico** | Colesterolo (Tot, HDL, LDL), Trigliceridi | `2093-3`, `2571-8` | `SwiftData FHIR R4 Vault (Observation)` |
| ⚖️ **Antropometria** | Peso, Altezza, BMI, Massa Grassa | `29463-7`, `39156-5` | `HKQuantityType (.bodyMass, .bodyMassIndex)` |
| 💊 **Vitamine Sieriche** | 25-OH Vitamina D, B12, Folati | `1989-3`, `2132-9` | `SwiftData FHIR R4 Vault (Observation)` |
| 🧪 **Elettroliti Sierici** | Sodio, Potassio nel Siero | `2951-2`, `2823-3` | `SwiftData FHIR R4 Vault (Observation)` |

---

## 👤 Autore & Attribuzione

Il progetto **RosettaEdge** è ideato, formalizzato e sviluppato in modo indipendente da:

- **Autore:** [Alessandro Mainardi](https://alexmaina.dev/)
- **ORCID:** [0009-0003-7003-7247](https://orcid.org/0009-0003-7003-7247)
- **Wikidata:** [Q141886579](https://www.wikidata.org/wiki/Q141886579)
- **Concept DOI:** [10.5281/zenodo.23781231](https://doi.org/10.5281/zenodo.23781231) (Zenodo / OpenAIRE)
- **Contatto:** `maina@alexmaina.dev` · Sito Ufficiale: [alexmaina.dev](https://alexmaina.dev/)
- **Licenza Codice Sorgente:** [GNU General Public License v3.0 (GPL-3.0)](https://www.gnu.org/licenses/gpl-3.0.html)
- **Licenza Monografia e Documentazione:** [Creative Commons Attribuzione 4.0 Internazionale (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
