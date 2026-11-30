# Labtainers Modern — istruzioni per gli studenti

Questo repository distribuisce laboratori modernizzati per il corso di **Cyber Security e Digital Forensics**, utilizzabili sulla **VM ufficiale Labtainers** fornita agli studenti.

I laboratori sono basati su Ubuntu 24.04 e includono strumenti aggiornati per l'analisi delle vulnerabilità e la sicurezza dei sistemi.

Non è necessario installare Docker separatamente, compilare immagini Docker o disporre di un account GitHub.

## Laboratori disponibili

| Laboratorio | Argomento | Release IModule |
|---|---|---|
| `bufoverflow-modern` | Buffer overflow, analisi della memoria e tecniche di exploit | `v1.0.1` |
| `buf64-modern` | Buffer overflow su architettura x86-64 ed esecuzione di shellcode | `buf64-modern-v1.0.1` |
| `retlibc-modern` | Return-to-libc su architettura x86 a 32 bit | `retlibc-modern-v1.0.0` (Experimental) |
| `formatstring-modern` | Vulnerabilità di format string su architettura x86 a 32 bit | `formatstring-modern-v0.1.0` (Experimental) |

### bufoverflow-modern

Laboratorio dedicato allo studio delle vulnerabilità di buffer overflow e delle tecniche di analisi e sfruttamento della memoria.

**Ambiente:** Ubuntu 24.04.5 LTS, GCC 13, GDB 15.1, pwndbg e Pwntools.

**Immagine Docker pubblica:**

`ghcr.io/cybersecurity-teaching-labs/bufoverflow-modern.bufoverflow.student:latest`

### buf64-modern

Laboratorio dedicato allo sfruttamento di buffer overflow su architettura x86-64, con l'obiettivo di eseguire shellcode e ottenere una shell non privilegiata.

**Ambiente:** Ubuntu 24.04 LTS, GCC 13, GDB 15.1, pwndbg, Pwntools e NASM.

La dimensione del buffer vulnerabile è parametrizzata individualmente da Labtainers.

**Immagine Docker pubblica:**

`ghcr.io/cybersecurity-teaching-labs/buf64-modern.buf64.student:latest`

### retlibc-modern

Laboratorio dedicato allo studio degli attacchi **return-to-libc** su architettura x86 a 32 bit.

L'esercitazione permette di analizzare un programma vulnerabile a buffer overflow, studiare l'organizzazione dello stack e le convenzioni di chiamata delle funzioni, individuare funzioni della libreria C e comprendere come sia possibile reindirizzare il flusso di esecuzione verso codice già presente in memoria.

Vengono inoltre analizzate alcune contromisure, tra cui NX e stack canary.

**Ambiente:** Ubuntu 24.04 LTS, GCC 13, GDB 15.1, pwndbg e Pwntools, con supporto per programmi x86 a 32 bit.

La dimensione del buffer vulnerabile è parametrizzata individualmente da Labtainers.

**Immagine Docker pubblica:**

`ghcr.io/cybersecurity-teaching-labs/retlibc-modern.retlibc.student:latest`

**Stato: Experimental.** Sono stati verificati l'ambiente di esecuzione, il buffer overflow, il controllo dell'indirizzo di ritorno, il trasferimento del controllo verso una funzione della libc mediante GDB e il funzionamento della protezione stack canary. Non è stata ancora completata la validazione end-to-end di un exploit return-to-libc costruito esclusivamente tramite il file di input vulnerabile.

Il grading automatico non è previsto per questa versione.

### formatstring-modern

Laboratorio dedicato allo studio delle vulnerabilità di **format string** su architettura x86 a 32 bit. L'esercitazione permette di osservare la lettura di valori dallo stack tramite specificatori di formato controllati dall'utente, comprendere il funzionamento di `%n` e confrontare il comportamento di un programma vulnerabile con quello di una versione corretta.

**Ambiente:** Ubuntu 24.04 LTS, compilazione x86 a 32 bit, GDB/pwndbg e Pwntools.

**Immagine Docker pubblica:**

`ghcr.io/cybersecurity-teaching-labs/formatstring-modern.formatstring.student:latest`

**Stato: Experimental.** Sono stati verificati l'avvio sulla VM ufficiale, l'esecuzione normale, la lettura dello stack mediante format string, la correzione della chiamata a `printf` e il funzionamento dello specificatore `%n` in un programma dimostrativo. **Non è stata ancora validata la modifica delle variabili `secret[]` mediante input al programma vulnerabile.**

## 1. Installazione dei laboratori

L'installazione deve essere effettuata una sola volta per ciascun laboratorio.

Aprire un terminale nella VM ufficiale Labtainers e posizionarsi nella directory:

```bash
cd ~/labtainer/trunk/scripts/labtainer-student
```

### Installazione di bufoverflow-modern

**1. Installare l'IModule:**

```bash
./bin/imodule https://github.com/cybersecurity-teaching-labs/labtainers-distribution/releases/download/v1.0.1/bufoverflow-modern-imodule-v1.0.1.tar
```

**2. Scaricare l'immagine Docker:**

```bash
docker pull ghcr.io/cybersecurity-teaching-labs/bufoverflow-modern.bufoverflow.student:latest
```

### Installazione di buf64-modern

**1. Installare l'IModule:**

```bash
./bin/imodule https://github.com/cybersecurity-teaching-labs/labtainers-distribution/releases/download/buf64-modern-v1.0.1/buf64-modern-imodule-v1.0.1.tar
```

**2. Scaricare l'immagine Docker:**

```bash
docker pull ghcr.io/cybersecurity-teaching-labs/buf64-modern.buf64.student:latest
```

### Installazione di retlibc-modern

**1. Installare l'IModule:**

```bash
./bin/imodule https://github.com/cybersecurity-teaching-labs/labtainers-distribution/releases/download/retlibc-modern-v1.0.0/retlibc-modern-imodule-v1.0.0.tar
```

**2. Scaricare l'immagine Docker:**

```bash
docker pull ghcr.io/cybersecurity-teaching-labs/retlibc-modern.retlibc.student:latest
```

### Installazione di formatstring-modern

**1. Installare l'IModule:**

```bash
./bin/imodule https://github.com/cybersecurity-teaching-labs/labtainers-distribution/releases/download/formatstring-modern-v0.1.0/formatstring-modern-imodule-v0.1.0.tar
```

**2. Scaricare l'immagine Docker:**

```bash
docker pull ghcr.io/cybersecurity-teaching-labs/formatstring-modern.formatstring.student:latest
```

### Note sull'installazione

Le immagini Docker sono pubbliche e non richiedono autenticazione a GitHub Container Registry.

Il download può richiedere alcuni minuti, a seconda della velocità della connessione e delle immagini già presenti sulla VM.

**Il comando `docker pull` è necessario per garantire la compatibilità con la versione di Labtainers fornita per il corso**, che potrebbe non individuare automaticamente le immagini ospitate su GHCR.

Dopo il primo download, non è necessario ripetere l'operazione per ogni avvio del laboratorio.

Non utilizzare `docker build`, `docker login` o altri comandi di configurazione Docker, salvo indicazione esplicita del docente.

## 2. Avvio dei laboratori

Aprire un terminale nella VM ufficiale:

```bash
cd ~/labtainer/trunk/scripts/labtainer-student
```

### Avvio di bufoverflow-modern

```bash
./bin/labtainer bufoverflow-modern
```

Si aprirà il terminale del container `ubuntu@bufoverflow`.

### Avvio di buf64-modern

```bash
./bin/labtainer buf64-modern
```

Si aprirà il terminale del container `ubuntu@buf64`.

### Avvio di retlibc-modern

```bash
./bin/labtainer retlibc-modern
```

Si aprirà il terminale del container `ubuntu@retlibc`.

### Avvio di formatstring-modern

```bash
./bin/labtainer formatstring-modern
```

Si aprirà il terminale del container `ubuntu@formatstring`.

Seguire le istruzioni disponibili nel manuale dell'esercitazione.

Tutte le attività devono essere svolte esclusivamente nell'ambiente didattico predisposto.

## 3. Svolgimento delle esercitazioni

Ogni laboratorio contiene programmi e strumenti necessari allo svolgimento dell'attività.

Per consultare la documentazione, utilizzare il manuale reso disponibile da Labtainers all'avvio.

### Strumenti disponibili

A seconda del laboratorio, sono disponibili:

- GCC per la compilazione dei programmi C.
- GDB e pwndbg per l'analisi dinamica e il debugging.
- Pwntools per lo sviluppo e l'analisi di exploit.
- NASM per l'assemblaggio di codice x86-64.

Le configurazioni dei laboratori sono predisposte per consentire lo studio controllato delle vulnerabilità.

Non modificare le impostazioni globali di sicurezza della VM, del kernel o di Docker.

### Indicazioni specifiche per retlibc-modern

Il laboratorio utilizza programmi x86 a 32 bit e comprende un programma intenzionalmente vulnerabile, il cui codice sorgente è disponibile agli studenti.

Il file `exploit.c` fornito nel laboratorio è uno scheletro da completare durante l'esercitazione: **non è previsto che venga compilato senza modifiche**.

Il laboratorio include anche attività di analisi del comportamento del programma e delle protezioni dello stack.

Data la natura sperimentale della release, eventuali anomalie riscontrate durante l'esercitazione devono essere segnalate al docente, indicando i comandi utilizzati e i messaggi prodotti dagli strumenti.

### Indicazioni specifiche per formatstring-modern

Il programma `vul_prog` utilizza una chiamata a `printf` con una stringa di formato controllata dall'utente. Il laboratorio consente di osservare la lettura di dati dallo stack e di analizzare lo specificatore `%n`, insieme alle modalità corrette di stampa dei dati inseriti dall'utente.

Questa release è sperimentale: l'esercizio di modifica delle variabili `secret[]` attraverso l'input vulnerabile non è stato ancora validato end-to-end. Segnalare al docente eventuali anomalie, riportando comandi ed errori.

## 4. Chiusura del laboratorio e salvataggio della consegna

Al termine dell'esercitazione, uscire dalla shell del laboratorio, se necessario:

```bash
exit
```

Tornare al terminale della VM ufficiale e posizionarsi nella directory:

```bash
cd ~/labtainer/trunk/scripts/labtainer-student
```

Eseguire:

```bash
./bin/stoplab
```

Labtainers arresta il laboratorio e salva automaticamente i risultati, quando previsti e disponibili.

Il percorso dei risultati viene visualizzato al termine dell'operazione.

### Risultati di bufoverflow-modern

Directory:

```text
/home/student/labtainer_xfer/bufoverflow-modern
```

Verificare il file di consegna:

```bash
ls -lh ~/labtainer_xfer/bufoverflow-modern/*.lab
```

### Risultati di buf64-modern

Directory:

```text
/home/student/labtainer_xfer/buf64-modern
```

Verificare il file di consegna:

```bash
ls -lh ~/labtainer_xfer/buf64-modern/*.lab
```

### Risultati di retlibc-modern

Directory:

```text
/home/student/labtainer_xfer/retlibc-modern
```

Verificare gli eventuali file di consegna:

```bash
ls -lh ~/labtainer_xfer/retlibc-modern/
```

Per `retlibc-modern` non è previsto il grading automatico. Le modalità di valutazione e consegna saranno indicate dal docente.

### Risultati di formatstring-modern

Directory:

```text
/home/student/labtainer_xfer/formatstring-modern
```

Per verificare gli eventuali risultati disponibili:

```bash
ls -lh ~/labtainer_xfer/formatstring-modern/
```

Le modalità di valutazione e consegna per questa versione sperimentale saranno indicate dal docente.

### Consegna

**Per i laboratori che prevedono la consegna di un file `.lab`, consegnare tale file** seguendo le istruzioni comunicate dal docente.

Non estrarre, rinominare o modificare il contenuto del file `.lab`.

Non consegnare gli archivi ZIP contenuti al suo interno.

Per `retlibc-modern`, attenersi alle specifiche istruzioni di consegna comunicate dal docente.

## 5. Problemi comuni

### Il comando `labtainer` non trova l'immagine Docker

Messaggi possibili:

```text
Unable to reach DockerHub
Could not find image info
```

Verificare di avere eseguito il comando `docker pull` relativo al laboratorio.

Per controllare le immagini disponibili:

```bash
docker image ls
```

Se l'immagine manca, ripetere il download indicato nella sezione di installazione.

### Docker restituisce `unauthorized` oppure `denied`

Verificare la connessione Internet e che il nome dell'immagine sia stato copiato correttamente.

Le immagini distribuite per il corso sono pubbliche: non è necessario eseguire `docker login`.

Se il problema persiste, conservare il messaggio completo e contattare il docente.

### Il laboratorio non è riconosciuto

Verificare di avere installato l'IModule corretto.

Per visualizzare gli IModule registrati:

```bash
cd ~/labtainer/trunk/scripts/labtainer-student
./bin/imodule -l
```

Se necessario, reinstallare l'IModule utilizzando l'URL indicato nella sezione di installazione.

### `stoplab` segnala l'assenza di `instr_config/results.config`

L'IModule potrebbe essere incompleto o non aggiornato.

Reinstallare la versione indicata per il laboratorio e ripetere l'operazione.

### Non viene generato il file `.lab`

Verificare l'output di `stoplab` e la directory `~/labtainer_xfer/`.

Non eliminare manualmente i container e non modificare i risultati.

Conservare l'errore completo e contattare il docente.

### `exploit.c` non viene compilato in retlibc-modern

Il sorgente iniziale contiene intenzionalmente dei segnaposto che gli studenti devono sostituire durante lo svolgimento dell'esercitazione.

Gli errori relativi a identificatori come `X`, `Y`, `Z` o all'espressione `some address` sono quindi previsti quando si tenta di compilare il file originale senza averlo completato.

### In formatstring-modern l'input `%08x` stampa valori di memoria

È il comportamento atteso del programma intenzionalmente vulnerabile, non un malfunzionamento del terminale. Seguire le indicazioni del manuale e limitare gli esperimenti al container del laboratorio.

### Problemi con GDB o pwndbg

Utilizzare gli strumenti già installati nel container.

Non reinstallare o aggiornare autonomamente pwndbg, GDB o le dipendenze Python.

Se GDB non si avvia correttamente, conservare il messaggio d'errore e segnalarlo al docente.

### Problemi con comandi multilinea

Il terminale Labtainers può interferire con particolari costruzioni della shell, inclusi alcuni here-document e comandi incollati su più righe.

Se un comando non viene interpretato correttamente, riprovare impartendo le istruzioni singolarmente.

## 6. Aggiornamenti

Utilizzare esclusivamente gli URL e le versioni comunicati dal docente.

Gli IModule sono distribuiti tramite release GitHub; le immagini Docker sono pubblicate su GitHub Container Registry.

Il tag Docker `latest` identifica la versione disponibile per l'utilizzo corrente, ma può cambiare nel tempo.

Le versioni contrassegnate come **Experimental** sono distribuite per uso didattico, ma possono presentare funzionalità non ancora completamente validate.

Non aggiornare autonomamente i laboratori durante lo svolgimento delle esercitazioni, salvo indicazione del docente.

## 7. Utilizzo autorizzato

I laboratori contengono programmi intenzionalmente vulnerabili e configurazioni appositamente predisposte per finalità didattiche.

Le tecniche di analisi e sfruttamento delle vulnerabilità devono essere utilizzate esclusivamente negli ambienti autorizzati del corso.

Non applicare queste tecniche a sistemi o servizi esterni senza esplicita autorizzazione.
