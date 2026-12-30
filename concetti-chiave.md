# Concetti chiave — Informatica per i concorsi pubblici

Mappa dei concetti che ricorrono più spesso nella prova di informatica dei concorsi pubblici. Due parti: **informatica di base** (hardware, software, reti, office automation, sicurezza) e **PA digitale** (Codice dell'amministrazione digitale, accessibilità, protezione dei dati personali). Per ogni voce: cosa dice in una riga e perché va ricordata. In fondo, la tabella dei numeri da sapere a memoria.

> Fonti della parte normativa: d.lgs. 7 marzo 2005, n. 82 (Codice dell'amministrazione digitale, CAD) e legge 9 gennaio 2004, n. 4, testo vigente su [Normattiva](https://www.normattiva.it); Regolamento (UE) 2016/679 (GDPR, Regolamento generale sulla protezione dei dati) e Regolamento (UE) 910/2014 (eIDAS, identificazione elettronica e servizi fiduciari), come modificato dal Regolamento (UE) 2024/1183, su [EUR-Lex](https://eur-lex.europa.eu). La parte tecnica riporta solo concetti standard, senza riferimenti a versioni di prodotti commerciali. Aggiornato: dicembre 2026.

## Parte 1. Informatica di base

### Hardware e software

| Concetto | Cosa è | Da ricordare |
|----------|--------|--------------|
| Hardware | La parte fisica del computer | CPU, memorie, periferiche, scheda madre |
| Software | I programmi | Software di sistema (sistema operativo, driver) e software applicativo (videoscrittura, browser, gestionali) |
| CPU (Central Processing Unit) | Unità centrale di elaborazione | Esegue le istruzioni; contiene l'unità di controllo (CU, Control Unit) e l'unità aritmetico-logica (ALU, Arithmetic Logic Unit) |
| RAM (Random Access Memory, memoria ad accesso casuale) | Memoria centrale di lavoro | Volatile: perde i dati quando si spegne il computer; contiene programmi e dati in uso |
| ROM (Read Only Memory, memoria di sola lettura) | Memoria non modificabile nell'uso normale | Non volatile; contiene il firmware di avvio |
| Memoria cache | Memoria piccola e molto veloce vicino alla CPU | Riduce i tempi di accesso ai dati usati più spesso |
| Memorie di massa | Dischi fissi (HDD, Hard Disk Drive), unità a stato solido (SSD, Solid State Drive), chiavette USB, dischi ottici | Non volatili: conservano i dati a computer spento. Gli SSD non hanno parti in movimento |
| Periferiche di input | Tastiera, mouse, scanner, microfono | Portano dati dentro il computer |
| Periferiche di output | Monitor, stampante, altoparlanti | Portano dati fuori dal computer |
| Periferiche di input/output | Touchscreen, modem, unità di memoria esterne | Fanno entrambe le cose |
| Firmware | Software memorizzato nell'hardware | Esempio: il programma di avvio della scheda madre |
| Software libero / open source | Codice sorgente disponibile e modificabile secondo la licenza | Non significa per forza gratuito: conta la licenza |
| Freeware / shareware | Gratuito / gratuito in prova o con limiti | Il codice sorgente di solito non è disponibile |

### Unità di misura

| Concetto | Valore | Da ricordare |
|----------|--------|--------------|
| Bit | Cifra binaria: 0 o 1 | È l'unità minima di informazione |
| Byte | 8 bit | Con 1 byte si rappresentano 2⁸ = 256 valori diversi |
| Prefissi decimali (SI, Sistema internazionale di unità di misura) | kB = 1000 byte; MB = 1000 kB; GB = 1000 MB; TB = 1000 GB | Multipli di 1000 (10³). Il prefisso "kilo" si scrive con la k minuscola |
| Prefissi binari (IEC, Commissione elettrotecnica internazionale) | KiB = 1024 byte; MiB = 1024 KiB; GiB = 1024 MiB; TiB = 1024 GiB | Multipli di 1024 (2¹⁰). Si leggono kibibyte, mebibyte, gibibyte, tebibyte |
| L'uso tradizionale | Molti testi e quiz scrivono "1 KB = 1024 byte" | È un uso diffuso ma ambiguo: secondo SI e IEC 1024 byte sono 1 KiB. Leggi bene le opzioni della domanda |
| Velocità di trasmissione | bit al secondo (bit/s, kbit/s, Mbit/s, Gbit/s) | Si misura in bit, non in byte: 8 Mbit/s = 1 MB/s |
| Sistema binario | Base 2 (cifre 0 e 1) | 1010₂ = 8 + 2 = 10 |
| Sistema esadecimale | Base 16 (cifre 0-9 e A-F) | Una cifra esadecimale = 4 bit; FF₁₆ = 255 |
| Codifica dei caratteri | ASCII (American Standard Code for Information Interchange) a 7 bit, 128 caratteri; Unicode per tutti gli alfabeti | UTF-8 (Unicode Transformation Format a 8 bit) è la codifica Unicode più usata sul web |
| Risoluzione dello schermo | Pixel in larghezza × altezza | Più pixel, più dettaglio |

### Sistemi operativi e file

| Concetto | Cosa è | Da ricordare |
|----------|--------|--------------|
| Sistema operativo | Software che gestisce hardware, memoria, processi, file e utenti | Fa da tramite tra l'hardware e le applicazioni |
| Interfaccia grafica (GUI, Graphical User Interface) e a riga di comando (CLI, Command Line Interface) | Finestre e icone / comandi testuali | Due modi diversi di dare comandi allo stesso sistema |
| Multitasking | Esecuzione di più programmi nello stesso periodo | Il sistema operativo assegna a turno la CPU ai processi |
| File system | Modo in cui i file sono organizzati sul disco | Struttura ad albero di cartelle (directory) |
| Percorso (path) | Indirizzo di un file nell'albero delle cartelle | Assoluto (dalla radice) o relativo (dalla cartella corrente) |
| Estensione | Parte del nome dopo il punto | Indica il tipo di file: .pdf, .txt, .csv, .jpg, .zip |
| Compressione | Riduzione della dimensione di un file | Senza perdita (zip, png) o con perdita (jpg, mp3) |
| Driver | Software che fa dialogare il sistema operativo con una periferica | Senza driver la periferica non funziona correttamente |
| Formato aperto | Formato pubblico, documentato e neutro rispetto agli strumenti | Definito dal CAD, art. 1, lett. l-bis |

### Reti e Internet

| Concetto | Cosa è | Da ricordare |
|----------|--------|--------------|
| LAN, MAN, WAN (Local, Metropolitan, Wide Area Network) | Rete locale, metropolitana, geografica | Classificazione per estensione; Internet è la rete delle reti |
| Client e server | Chi chiede un servizio e chi lo fornisce | Il browser è un client, il sito risponde da un server |
| Router | Instrada i pacchetti tra reti diverse | Collega la rete di casa o dell'ufficio a Internet |
| Switch | Collega i dispositivi della stessa rete locale | Smista i dati verso il dispositivo destinatario |
| TCP/IP (Transmission Control Protocol / Internet Protocol) | Famiglia di protocolli su cui si basa Internet | IP indirizza i pacchetti, TCP ne garantisce la consegna ordinata |
| Indirizzo IP | Identifica un dispositivo in rete | IPv4: 32 bit, scritto in 4 numeri da 0 a 255 separati da punti (es. 192.168.1.10); IPv6: 128 bit, in esadecimale |
| DNS (Domain Name System) | Sistema dei nomi di dominio | Traduce un nome (es. www.esempio.it) nell'indirizzo IP corrispondente |
| URL (Uniform Resource Locator) | Indirizzo di una risorsa sul web | Protocollo + dominio + percorso (es. https://www.esempio.it/pagina) |
| HTTP / HTTPS (HyperText Transfer Protocol / Secure) | Protocollo del web / versione cifrata | HTTPS protegge i dati in transito con TLS (Transport Layer Security); porte standard 80 e 443 |
| FTP (File Transfer Protocol) | Protocollo per il trasferimento di file | Non cifrato nella versione base |
| Email: SMTP (Simple Mail Transfer Protocol) | Protocollo di invio della posta | Serve a spedire e a inoltrare tra server |
| Email: POP3 (Post Office Protocol, versione 3) e IMAP (Internet Message Access Protocol) | Protocolli di ricezione | POP3 scarica i messaggi sul dispositivo; IMAP li lascia sul server e sincronizza più dispositivi |
| CC e CCN | Copia conoscenza / copia conoscenza nascosta | I destinatari in CCN non sono visibili agli altri |
| Cloud | Risorse e servizi forniti via rete | IaaS (Infrastructure as a Service), PaaS (Platform as a Service), SaaS (Software as a Service): infrastruttura, piattaforma, software come servizio |
| Wi-Fi | Rete locale senza fili | Va protetta con una cifratura robusta e una password forte |

### Office automation

| Concetto | Cosa è | Da ricordare |
|----------|--------|--------------|
| Videoscrittura | Programmi per scrivere e impaginare testi | Stili, intestazioni e piè di pagina, sommario automatico, revisioni, stampa unione |
| Stampa unione | Unisce un documento modello con un elenco di dati | Serve per lettere personalizzate, etichette, buste |
| Foglio di calcolo | Griglia di celle in righe (numeri) e colonne (lettere) | La cella si indica con colonna e riga: B3 |
| Formula | Inizia con il segno = | =A1+B1 somma i valori delle due celle |
| Riferimento relativo | A1 | Copiando la formula, cambia rispetto alla nuova posizione |
| Riferimento assoluto | $A$1 | Copiando la formula, resta fisso |
| Riferimento misto | $A1 oppure A$1 | Resta fissa solo la parte preceduta dal $ (colonna o riga) |
| Intervallo | A1:A10 | Tutte le celle da A1 ad A10 |
| SOMMA | =SOMMA(A1:A10) | Somma i valori dell'intervallo |
| MEDIA | =MEDIA(A1:A10) | Media aritmetica dei valori numerici; le celle vuote non contano |
| SE | =SE(test; valore_se_vero; valore_se_falso) | Restituisce un risultato diverso a seconda che la condizione sia vera o falsa |
| CERCA.VERT | =CERCA.VERT(valore; tabella; indice_colonna; FALSO) | Cerca il valore nella prima colonna della tabella e restituisce il dato della colonna indicata; FALSO chiede la corrispondenza esatta |
| Separatore degli argomenti | Punto e virgola con le impostazioni in italiano | Con le impostazioni in inglese si usa la virgola e le funzioni hanno nomi inglesi (es. SUM, IF, VLOOKUP) |
| Errori tipici | #DIV/0!, #N/D, #VALORE!, #RIF! | Divisione per zero, valore non trovato, tipo di dato sbagliato, riferimento non valido |
| Grafici | Istogramma, linee, torta | La torta mostra parti di un totale |
| Presentazioni | Diapositive con testo, immagini, grafici | Schema diapositiva (master) per uniformare la grafica, transizioni tra diapositive, animazioni sugli oggetti |
| Formato CSV (Comma-Separated Values) | Testo con valori separati da un delimitatore | Formato aperto, leggibile da quasi tutti i programmi |
| Formato PDF (Portable Document Format) | Documento con impaginazione fissa | Esiste la variante PDF/A, dove A sta per archiviazione, per l'archiviazione a lungo termine |

### Sicurezza informatica

| Concetto | Cosa è | Da ricordare |
|----------|--------|--------------|
| Riservatezza, integrità, disponibilità | I tre obiettivi della sicurezza | Il CAD li richiama per il documento informatico (art. 20, co. 4) |
| Malware | Software malevolo | Termine generale che comprende tutti i tipi sotto |
| Virus | Si attacca a un file o programma ospite | Si attiva quando il file viene aperto o eseguito |
| Worm | Si replica e si diffonde da solo in rete | Non ha bisogno di un file ospite |
| Trojan (cavallo di Troia) | Si presenta come programma utile | Nasconde funzioni dannose; non si replica da solo |
| Ransomware | Cifra o blocca i dati e chiede un riscatto | La difesa migliore è un backup recente e separato |
| Spyware e keylogger | Spiano l'attività, registrano i tasti | Rubano password e dati |
| Phishing | Messaggio ingannevole che imita un mittente fidato | Chiede di cliccare un link o di inserire credenziali. Smishing via SMS, vishing via telefono |
| Ingegneria sociale | Manipolazione delle persone | Sfrutta fiducia, urgenza, paura |
| Password robusta | Lunga, non prevedibile, diversa per ogni servizio | Un gestore di password aiuta a non riusarle |
| Autenticazione a più fattori (MFA, Multi-Factor Authentication) | Almeno due fattori di categorie diverse | Qualcosa che sai (password), che hai (telefono, smart card), che sei (impronta). Due password non sono due fattori |
| Cifratura | Rende i dati illeggibili senza la chiave | Simmetrica (una chiave) e asimmetrica (chiave pubblica e privata, base della firma digitale) |
| Firewall | Filtra il traffico di rete secondo regole | Non sostituisce l'antivirus |
| Antivirus | Rileva e rimuove malware | Va tenuto aggiornato |
| Aggiornamenti | Correggono le vulnerabilità | Rimandarli lascia aperte falle note |
| Backup | Copia di sicurezza dei dati | Completo, incrementale (modifiche dall'ultimo backup di qualsiasi tipo), differenziale (modifiche dall'ultimo completo). Va conservato separato e provato con un ripristino |
| Regola 3-2-1 | Buona pratica per i backup | 3 copie dei dati, su 2 supporti diversi, 1 fuori sede |

## Parte 2. PA digitale

### Codice dell'amministrazione digitale (d.lgs. 82/2005)

| Articolo | Contenuto | Da ricordare |
|----------|-----------|--------------|
| Art. 1 | Definizioni del CAD | Documento informatico (lett. p), firma digitale (lett. s), domicilio digitale (lett. n-ter), identità digitale (lett. u-quater), PEC, posta elettronica certificata (lett. v-bis), carta d'identità elettronica, CIE (lett. c). Per le altre firme valgono le definizioni del Regolamento eIDAS (co. 1-bis) |
| Art. 1, lett. p | Documento informatico | Documento elettronico che contiene la rappresentazione informatica di atti, fatti o dati giuridicamente rilevanti. Il documento analogico è la rappresentazione non informatica (lett. p-bis) |
| Art. 1, lett. n-ter | Domicilio digitale | Indirizzo elettronico eletto presso un servizio di PEC o un servizio elettronico di recapito certificato qualificato, valido per le comunicazioni con valore legale |
| Art. 2 | Ambito | Si applica alle PA dell'art. 1, co. 2, d.lgs. 165/2001 (comprese autorità di sistema portuale e autorità amministrative indipendenti), ai gestori di servizi pubblici per i servizi di pubblico interesse e alle società a controllo pubblico, escluse le quotate che non sono gestori (co. 2). Le parti su documento informatico, firme, conservazione, domicilio e identità digitale valgono anche per i privati (co. 3) |
| Art. 3-bis | Identità e domicilio digitale | Chiunque ha diritto di accedere ai servizi online con la propria identità digitale (co. 01). PA, professionisti iscritti in albi e imprese hanno l'obbligo di un domicilio digitale (co. 1); i cittadini ne hanno la facoltà (co. 1-bis). Le PA comunicano esclusivamente tramite il domicilio digitale con il cittadino che lo ha dichiarato (co. 4); per chi non lo ha, la data da cui le comunicazioni saranno solo elettroniche va fissata con un DPCM e intanto si usa la copia analogica per posta (co. 3-bis e 4-bis) |
| Art. 5 | Pagamenti elettronici | Le PA sono obbligate ad accettare i pagamenti elettronici tramite la piattaforma messa a disposizione dalla Presidenza del Consiglio (co. 1-2), nota come pagoPA |
| Art. 6 | Uso del domicilio digitale | Le comunicazioni ai domicili digitali equivalgono alla raccomandata con ricevuta di ritorno e alla notificazione per posta, salvo diversa disposizione di legge |
| Artt. 6-bis, 6-ter, 6-quater | Elenchi dei domicili digitali | INI-PEC (Indice nazionale dei domicili digitali delle imprese e dei professionisti) per imprese e professionisti iscritti in albi (6-bis); indice delle PA, dei gestori di servizi pubblici e delle società a controllo pubblico (6-ter); indice delle persone fisiche, dei professionisti non iscritti in albi e degli altri enti privati, gestito dall'AgID (6-quater) |
| Art. 14-bis | AgID (Agenzia per l'Italia digitale) | Agenzia per l'Italia digitale: emana Linee guida, vigila sul CAD, redige il Piano triennale per l'informatica nella PA, approvato entro il 30 settembre di ogni anno |
| Art. 17 | Responsabile per la transizione al digitale (RTD) | Ogni amministrazione dello Stato affida a un unico ufficio dirigenziale generale la transizione al digitale; il responsabile ha competenze tecnologiche, di informatica giuridica e manageriali e risponde direttamente all'organo di vertice politico (co. 1-ter). Le PA diverse dallo Stato individuano l'ufficio tra quelli dirigenziali o, se ne sono prive, tra le posizioni apicali, anche in forma associata (co. 1-sexies e 1-septies); se manca il vertice politico il responsabile risponde a quello amministrativo |
| Art. 17, co. 1-quater | Difensore civico per il digitale | Istituito presso l'AgID; chiunque può segnalare violazioni del CAD |
| Art. 20 | Valore del documento informatico | Soddisfa la forma scritta e ha l'efficacia dell'art. 2702 c.c. se ha una firma digitale, un'altra firma qualificata o una firma avanzata, oppure se è formato, previa identificazione informatica dell'autore, con un processo conforme ai requisiti fissati dall'AgID (co. 1-bis). Negli altri casi il giudice valuta liberamente forma scritta e valore probatorio |
| Art. 21, co. 2-bis | Atti che richiedono firme più forti | Le scritture private dell'art. 1350 c.c., nn. 1-12 (es. trasferimenti di immobili), se informatiche, vanno firmate con firma qualificata o digitale a pena di nullità |
| Artt. 22-23 | Copie | Copia informatica di documento analogico e copia analogica di documento informatico: hanno l'efficacia probatoria dell'originale se la conformità è attestata da un notaio o da un pubblico ufficiale autorizzato, oppure, se formate secondo le Linee guida o le regole tecniche, finché la conformità non è espressamente disconosciuta (art. 22, co. 2-3; art. 23, co. 1-2) |
| Art. 24 | Firma digitale | Si riferisce in modo univoco a un solo soggetto; sostituisce sigilli, timbri e contrassegni; richiede un certificato qualificato valido. Firma con certificato scaduto, revocato o sospeso equivale a mancata sottoscrizione (co. 4-bis) |
| Art. 40 | Formazione dei documenti | Le PA formano gli originali dei propri documenti con mezzi informatici |
| Art. 41 | Fascicolo informatico | Le PA raccolgono in un fascicolo informatico atti, documenti e dati del procedimento |
| Art. 43 | Conservazione | Gli obblighi di conservazione sono soddisfatti con documenti informatici conformi alle Linee guida; i documenti informatici da conservare per legge sono conservati in modo permanente con modalità digitali (co. 3) |
| Art. 48 | PEC | Trasmissione con ricevuta di invio e di consegna; equivale alla notificazione per posta, salvo diversa disposizione di legge. Ancora vigente, ma sarà abrogato quando entrerà in vigore il DPCM (decreto del Presidente del Consiglio dei ministri) che adegua la PEC al Regolamento eIDAS (art. 65, co. 7, d.lgs. 217/2017). Dove la legge consente la PEC si può usare anche un servizio elettronico di recapito certificato qualificato (art. 1, co. 1-ter) |
| Art. 64 | SPID (Sistema pubblico di identità digitale) | Sistema pubblico per la gestione dell'identità digitale, istituito a cura dell'AgID (co. 2-bis). Per i servizi in rete le PA usano SPID e CIE (co. 2-quater e 3-bis); è ammessa anche la Carta nazionale dei servizi, CNS (co. 2-nonies) |
| Art. 64-bis | Punto di accesso telematico | Le PA rendono disponibili i servizi online tramite il punto di accesso presso la Presidenza del Consiglio, anche da app per dispositivi mobili (nota come app IO). Dai 14 anni i minori possono usarlo senza l'assenso dei genitori, salvo i casi previsti dalla legge (co. 1-sexies) |
| Art. 65 | Istanze telematiche | Valide se firmate con le forme dell'art. 20, se l'autore è identificato con SPID, CIE o CNS, se formate tramite l'app del punto di accesso (art. 64-bis), se sottoscritte e presentate con copia del documento d'identità, o se inviate dal proprio domicilio digitale (o, in mancanza, da un indirizzo PEC o di recapito certificato qualificato, che vale come domicilio digitale speciale). Equivalgono alle istanze con firma autografa davanti al dipendente (co. 2) |
| Art. 71 | Linee guida | Adottate dall'AgID dopo una consultazione pubblica di 30 giorni, sentito il Garante e con il parere della Conferenza unificata |

### Firme elettroniche (Regolamento eIDAS e CAD)

| Tipo | Definizione | Da ricordare |
|------|-------------|--------------|
| Firma elettronica (semplice) | Dati elettronici collegati ad altri dati e usati dal firmatario per firmare (eIDAS, art. 3, n. 10) | Non le si possono negare effetti giuridici solo perché è elettronica (eIDAS, art. 25, par. 1); il giudice la valuta liberamente (CAD, art. 20) |
| Firma elettronica avanzata (FEA) | Connessa unicamente al firmatario, idonea a identificarlo, sotto il suo esclusivo controllo, collegata ai dati in modo da rilevare ogni modifica (eIDAS, art. 26, par. 1) | Soddisfa la forma scritta (CAD, art. 20, co. 1-bis) |
| Firma elettronica qualificata (FEQ) | Firma avanzata creata con un dispositivo qualificato e basata su un certificato qualificato (eIDAS, art. 3, n. 12) | Ha effetti equivalenti alla firma autografa (eIDAS, art. 25, par. 2); è riconosciuta in tutti gli Stati membri (art. 24-bis) |
| Firma digitale | Particolare firma qualificata basata su due chiavi crittografiche, una privata e una pubblica (CAD, art. 1, lett. s) | Con la chiave privata il titolare firma; con la chiave pubblica chiunque verifica provenienza e integrità |

### Accessibilità (legge 4/2004)

| Articolo | Contenuto | Da ricordare |
|----------|-----------|--------------|
| Art. 1 | Finalità | Tutela il diritto di accesso ai servizi informatici e telematici della PA anche per le persone con disabilità, in attuazione dell'art. 3 Cost. |
| Art. 2 | Definizioni | Accessibilità: capacità dei sistemi informatici, compresi siti web e app, di fornire servizi e informazioni fruibili senza discriminazioni, anche da chi usa tecnologie assistive |
| Art. 3 | Soggetti obbligati | PA, enti pubblici economici, concessionari di servizi pubblici e altri (co. 1); anche i privati che offrono servizi tramite siti o app con fatturato medio negli ultimi 3 anni superiore a 500 milioni di euro (co. 1-bis) |
| Art. 3-bis | Principi | Siti e app sono accessibili se percepibili, utilizzabili, comprensibili e solidi |
| Art. 4 | Obblighi | Nulli i contratti per realizzare o modificare siti e app che non prevedono il rispetto dei requisiti di accessibilità (co. 2) |
| Art. 9 | Responsabilità | Per le PA conta per la performance dei dirigenti e comporta responsabilità dirigenziale e disciplinare; per i grandi privati l'AgID può applicare una sanzione fino al 5% del fatturato |

### Protezione dei dati personali (Regolamento UE 2016/679, GDPR)

| Articolo | Contenuto | Da ricordare |
|----------|-----------|--------------|
| Art. 4, n. 1 | Dato personale | Qualsiasi informazione su una persona fisica identificata o identificabile (l'interessato), anche tramite un identificativo online |
| Art. 4, n. 12 | Violazione dei dati personali (data breach) | Violazione di sicurezza che comporta distruzione, perdita, modifica, divulgazione non autorizzata o accesso ai dati, in modo accidentale o illecito |
| Art. 5, par. 1 | Principi | Liceità, correttezza e trasparenza; limitazione della finalità; minimizzazione; esattezza; limitazione della conservazione; integrità e riservatezza |
| Art. 5, par. 2 | Responsabilizzazione (accountability) | Il titolare rispetta i principi ed è in grado di dimostrarlo |
| Art. 6, par. 1 | Basi giuridiche | Consenso; contratto; obbligo legale; interessi vitali; compito di interesse pubblico o pubblici poteri; legittimo interesse. Il legittimo interesse non vale per le autorità pubbliche nell'esecuzione dei loro compiti |
| Art. 9 | Categorie particolari di dati | Origine razziale o etnica, opinioni politiche, convinzioni religiose o filosofiche, appartenenza sindacale, dati genetici e biometrici, salute, vita od orientamento sessuale: trattamento vietato salvo eccezioni |
| Art. 12, par. 3 | Risposta all'interessato | Entro 1 mese dal ricevimento della richiesta, prorogabile di 2 mesi se necessario per complessità e numero delle richieste |
| Artt. 15-22 | Diritti dell'interessato | Accesso, rettifica, cancellazione ("diritto all'oblio", art. 17), limitazione, portabilità (art. 20), opposizione (art. 21), diritto di non essere sottoposti a decisioni basate solo su trattamenti automatizzati (art. 22) |
| Art. 33 | Notifica del data breach al Garante | Senza ingiustificato ritardo e, ove possibile, entro 72 ore da quando il titolare ne è venuto a conoscenza; se in ritardo, con i motivi. Non serve se è improbabile un rischio per le persone |
| Art. 34 | Comunicazione agli interessati | Quando il rischio è elevato, senza ingiustificato ritardo |
| Art. 37 | Designazione del DPO (Data Protection Officer, responsabile della protezione dei dati) | Obbligatoria se il trattamento è effettuato da un'autorità pubblica o un organismo pubblico (esclusi i giudici nelle funzioni giurisdizionali) e quando le attività principali del titolare consistono nel monitoraggio regolare e sistematico degli interessati su larga scala o nel trattamento su larga scala di categorie particolari di dati o di dati su condanne e reati (par. 1). Più enti pubblici possono designare un unico DPO; può essere un dipendente o un esterno con contratto di servizi |
| Art. 38 | Posizione del DPO | Non riceve istruzioni sui suoi compiti, non può essere rimosso o penalizzato per averli svolti, riferisce direttamente al vertice |
| Art. 39 | Compiti del DPO | Informa e consiglia, sorveglia l'osservanza, dà pareri sulla valutazione d'impatto, coopera con l'autorità di controllo e ne è il punto di contatto |
| Art. 83 | Sanzioni | Fino a 10 milioni di euro o, per le imprese, al 2% del fatturato mondiale annuo dell'esercizio precedente, se superiore (par. 4); fino a 20 milioni o al 4% per principi, basi giuridiche, consenso, diritti degli interessati, trasferimenti verso paesi terzi e ordini dell'autorità (par. 5) |
| Art. 99 | Applicazione | Dal 25 maggio 2018; direttamente applicabile in tutti gli Stati membri |

## Numeri da sapere a memoria

| Cosa | Numero | Fonte |
|------|--------|-------|
| Bit in un byte | 8 | Standard |
| Valori rappresentabili con 1 byte | 256 (da 0 a 255) | Standard |
| 1 kB (SI) / 1 KiB (IEC) | 1000 byte / 1024 byte | SI, IEC |
| Bit di una cifra esadecimale | 4 | Standard |
| Bit di un indirizzo IPv4 / IPv6 | 32 / 128 | Standard |
| Porte standard HTTP / HTTPS | 80 / 443 | Standard |
| Caratteri dell'ASCII standard | 128 (7 bit) | Standard |
| Fattori diversi per la MFA | almeno 2, di categorie diverse | Buona pratica |
| Regola dei backup | 3 copie, 2 supporti, 1 fuori sede | Buona pratica |
| PA e gestori di pubblici servizi che comunicano solo tramite il domicilio digitale dichiarato dal cittadino | dal 1° gennaio 2013 (solo verso chi lo ha dichiarato) | CAD, art. 3-bis, co. 4 |
| Approvazione del Piano triennale per l'informatica nella PA | entro il 30 settembre di ogni anno | CAD, art. 14-bis |
| Parere AgID sui contratti informatici delle PA centrali | oltre 1 milione (procedura negoziata) / 2 milioni di euro (ristretta o aperta) | CAD, art. 14-bis, co. 2, lett. f |
| Consultazione pubblica sulle Linee guida AgID | 30 giorni | CAD, art. 71 |
| Età per usare da soli il punto di accesso (app IO) | 14 anni | CAD, art. 64-bis, co. 1-sexies |
| Riduzione della retribuzione di risultato dei dirigenti per violazione dell'art. 64-bis | non inferiore al 30% | CAD, art. 64-bis, co. 1-quinquies |
| Fatturato medio dei privati obbligati all'accessibilità | oltre 500 milioni di euro (ultimi 3 anni) | L. 4/2004, art. 3, co. 1-bis |
| Sanzione AgID per i privati non accessibili | fino al 5% del fatturato | L. 4/2004, art. 9, co. 1-bis |
| Notifica del data breach al Garante | entro 72 ore, ove possibile | GDPR, art. 33 |
| Risposta alle richieste dell'interessato | 1 mese, prorogabile di 2 mesi | GDPR, art. 12, par. 3 |
| Sanzioni GDPR | 10 milioni o 2% / 20 milioni o 4% del fatturato mondiale (per le imprese, se superiore) | GDPR, art. 83 |
| Applicazione del GDPR | dal 25 maggio 2018 | GDPR, art. 99 |
| Basi giuridiche del trattamento | 6 | GDPR, art. 6 |
| Principi del trattamento | 6, più la responsabilizzazione | GDPR, art. 5 |
