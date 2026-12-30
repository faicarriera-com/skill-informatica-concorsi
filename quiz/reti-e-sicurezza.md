# Quiz di informatica — Reti, Internet e sicurezza

Quiz a risposta multipla su reti, Internet, posta elettronica e sicurezza informatica, con soluzione e concetto di riferimento.

**1.** A cosa serve il DNS?
- A) A cifrare le pagine web
- B) A tradurre i nomi di dominio negli indirizzi IP corrispondenti
- C) A inviare la posta elettronica
- D) Ad assegnare la velocità della connessione

**Risposta:** B  
**Perché:** Il DNS (Domain Name System) permette di usare nomi come www.esempio.it invece degli indirizzi numerici. La cifratura del web è compito di HTTPS; l'invio della posta di SMTP.

**2.** Un indirizzo IPv4 è lungo:
- A) 8 bit
- B) 32 bit
- C) 64 bit
- D) 128 bit

**Risposta:** B  
**Perché:** IPv4 usa 32 bit, scritti come 4 numeri da 0 a 255 separati da punti (4 gruppi da 8 bit). 128 bit è la lunghezza di un indirizzo IPv6.

**3.** Quale protocollo si usa per inviare un messaggio di posta elettronica?
- A) IMAP
- B) POP3
- C) SMTP
- D) FTP

**Risposta:** C  
**Perché:** SMTP (Simple Mail Transfer Protocol) serve a spedire i messaggi e a inoltrarli tra server. IMAP (Internet Message Access Protocol) e POP3 (Post Office Protocol, versione 3) servono a ricevere: POP3 scarica i messaggi sul dispositivo, IMAP li lascia sul server e li sincronizza su più dispositivi. FTP (File Transfer Protocol) trasferisce file.

**4.** Che cosa garantisce l'uso di HTTPS al posto di HTTP?
- A) Che il sito sia affidabile e non sia una truffa
- B) Che i dati scambiati tra browser e server viaggino cifrati
- C) Che la pagina si carichi più velocemente
- D) Che il sito non contenga malware

**Risposta:** B  
**Perché:** HTTPS cifra la comunicazione con TLS (Transport Layer Security), proteggendo i dati in transito. Non dice nulla sull'onestà di chi gestisce il sito: anche un sito di phishing può usare HTTPS.

**5.** Un malware che si replica e si diffonde da solo in rete, senza bisogno di attaccarsi a un file ospite, è:
- A) Un virus
- B) Un worm
- C) Un trojan
- D) Uno spyware

**Risposta:** B  
**Perché:** Il worm si propaga autonomamente. Il virus ha bisogno di un file o programma ospite; il trojan si presenta come software utile ma non si replica da solo; lo spyware raccoglie informazioni di nascosto.

**6.** Un'email che imita la banca del destinatario e chiede di cliccare un link per "confermare i dati" è un tipico esempio di:
- A) Spam commerciale
- B) Phishing
- C) Backup
- D) Firewall

**Risposta:** B  
**Perché:** Il phishing usa messaggi ingannevoli che imitano mittenti fidati per rubare credenziali o dati. Si basa sull'ingegneria sociale: urgenza, paura, fiducia.

**7.** Quale combinazione realizza un'autenticazione a più fattori?
- A) Password e PIN
- B) Password e risposta a una domanda segreta
- C) Password e codice generato da un'app sul telefono dell'utente
- D) Due password diverse

**Risposta:** C  
**Perché:** I fattori devono appartenere a categorie diverse: qualcosa che sai (password), qualcosa che hai (telefono, smart card), qualcosa che sei (dato biometrico). Password, PIN e domanda segreta sono tutti "qualcosa che sai".

**8.** Un backup incrementale salva:
- A) Tutti i dati, ogni volta
- B) Solo i dati modificati dall'ultimo backup, di qualsiasi tipo
- C) Solo i dati modificati dall'ultimo backup completo
- D) Solo i file di sistema

**Risposta:** B  
**Perché:** L'incrementale copia le modifiche dall'ultimo backup eseguito (completo o incrementale). Il differenziale copia le modifiche dall'ultimo backup completo; il completo copia tutto.

**9.** Un ransomware:
- A) Rallenta la rete inviando pubblicità
- B) Cifra o blocca i dati e chiede un riscatto per renderli di nuovo accessibili
- C) Registra solo i siti visitati
- D) Protegge il computer dagli accessi non autorizzati

**Risposta:** B  
**Perché:** Il ransomware rende i dati inaccessibili e chiede un pagamento. La difesa più efficace è un backup recente, conservato separato dal sistema e verificato con prove di ripristino.

**10.** Quale dispositivo instrada i pacchetti tra reti diverse, ad esempio tra la rete dell'ufficio e Internet?
- A) Switch
- B) Router
- C) Stampante di rete
- D) Monitor

**Risposta:** B  
**Perché:** Il router collega reti diverse e sceglie il percorso dei pacchetti. Lo switch collega i dispositivi all'interno della stessa rete locale.
