# Informativa sulla privacy di INIBIXA Mail

[English](PRIVACY.md) · Italiano · [Español](PRIVACY.es.md)

Versione del 30 dicembre 2026, valida per INIBIXA Mail 1.8.2 e successive.

Questa informativa spiega quali dati tratta l'applicazione INIBIXA Mail per Windows, dove si trovano, a chi vengono comunicati e quali diritti ha l'utente. È redatta ai sensi degli articoli 12 e 13 del Regolamento (UE) 2016/679 (GDPR).

## 1. Titolare del trattamento

Simone Donetto, Italia (di seguito «l'autore»). Contatto: [inibixa.privacy@gmail.com](mailto:inibixa.privacy@gmail.com).

L'autore è titolare del trattamento per i dati descritti ai punti 5 e 6. Per i dati che restano sul PC o passano tra il PC e i servizi di posta non svolge alcun trattamento: non riceve la posta dell'utente e non ne decide l'uso.

## 2. In sintesi

- L'applicazione funziona sul PC dell'utente e comunica direttamente con i servizi di posta che l'utente collega.
- L'autore non dispone di server attraverso cui passi la posta. Non riceve messaggi, password o indirizzi e non può leggerli.
- L'applicazione non contiene pubblicità, non raccoglie statistiche e non traccia l'utente.

## 3. Dati conservati sul PC

| Dato | Dove si trova | Protezione |
|---|---|---|
| Messaggi, bozze, indirizzi, firme, impostazioni | Archivio dell'applicazione | Cifrato |
| Allegati scaricati o da inviare | Cartella dell'applicazione | Cifrati singolarmente |
| Password degli account, autorizzazioni di accesso, chiave dei dati | Gestione credenziali di Windows | Affidata a Windows e legata all'utente di Windows |
| Copie di sicurezza di account, bozze e posta in uscita | Cartella dell'applicazione | Cifrate |
| Registro tecnico degli errori | Cartella dell'applicazione | Non cifrato. Non contiene testi, indirizzi o password e non viene mai inviato |

La cifratura protegge i dati se qualcuno sottrae il disco o usa un altro utente dello stesso PC. Non li protegge da chi usa lo stesso utente di Windows, né da un programma dannoso eseguito dall'utente.

Non sono coperti dalla cifratura:

- gli **allegati aperti** con un altro programma, che restano in una cartella provvisoria fino alla chiusura dell'applicazione;
- ciò che l'utente **salva, stampa o copia**;
- le **notifiche**. Se non si cambia l'impostazione, indicano soltanto che è arrivata nuova posta. Se l'utente sceglie di mostrare mittente e oggetto, queste informazioni passano a Windows, che può mostrarle anche a schermo bloccato e conservarle nel centro notifiche. Il testo del messaggio non vi compare mai. La scelta si modifica in Impostazioni › Notifiche e vale per le notifiche successive: quelle già ricevute si rimuovono dal centro notifiche;
- i file di lavoro del **motore web di Windows** (WebView2), che mostra i messaggi in modalità privata.

## 4. Comunicazioni verso l'esterno

L'applicazione comunica soltanto con i seguenti soggetti.

- **I servizi di posta collegati dall'utente** (Apple, Google, Microsoft o altri), per ricevere, inviare e ordinare la posta. La connessione è sempre cifrata. Questi servizi ricevono ciò che ricevono da qualunque programma di posta, compreso l'indirizzo di rete (IP). Mentre l'utente scrive, la bozza viene salvata anche nella cartella Bozze del suo account, prima dell'invio.
- **La pagina di accesso di Microsoft**, se l'utente collega un account Outlook, Hotmail o Live. L'accesso avviene nel browser, dove l'indirizzo già scritto nell'applicazione risulta inserito. L'applicazione non vede la password: riceve l'indirizzo dell'account e un'autorizzazione a leggere e inviare la posta, che conserva in Gestione credenziali di Windows. L'autorizzazione si può revocare in ogni momento dalla [pagina dell'account Microsoft](https://microsoft.com/consent).
- **Il dominio dell'indirizzo di posta**, quando si aggiunge un account di un servizio che l'applicazione non conosce. Per individuare i server corretti, l'applicazione interroga il servizio DNS usato dal PC sulla parte dell'indirizzo che segue la chiocciola e prova a collegarsi a quel dominio con connessioni cifrate. In questa ricerca non trasmette l'indirizzo completo né la password.
- **I siti che ospitano le immagini contenute in un messaggio**, soltanto se l'utente sceglie di mostrarle. Se non si cambia l'impostazione sono bloccate, perché possono rivelare al mittente quando e da dove il messaggio è stato aperto.
- **I siti dei collegamenti aperti dall'utente**, compresi i collegamenti al sito di INIBIXA Mail. Si aprono nel browser, che segue le proprie regole.
- **Microsoft**, da cui l'applicazione si scarica e si aggiorna tramite Microsoft Store. L'applicazione è gratuita: non richiede pagamenti e non verifica licenze.

Windows, WebView2 e Microsoft Store appartengono a Microsoft, che può raccogliere dati per proprio conto secondo le proprie informative. INIBIXA Mail chiede a Windows di non segnalare i propri arresti anomali e disattiva, nel motore web, il controllo degli indirizzi e l'invio dei file di errore.

Quando si chiude la finestra, l'applicazione può restare attiva accanto all'orologio e continuare a ricevere la posta. L'opzione si disattiva in Impostazioni › Notifiche. L'avvio insieme a Windows è disattivato finché l'utente non lo sceglie.

## 5. Dati trattati dall'autore

**Dall'applicazione l'autore non riceve alcun dato.** I dati descritti ai punti 3 e 4 restano sul PC o passano direttamente tra il PC e i soggetti indicati.

**Microsoft Store** fornisce all'autore dati aggregati su download e uso. Microsoft può mostrargli anche segnalazioni tecniche di errore raccolte da Windows, se sono attive sul PC; l'applicazione chiede a Windows di non crearle.

**Recensioni.** Chi pubblica una recensione nel Microsoft Store mostra all'autore il nome usato nello Store, il Paese, il testo, il voto, la data e la versione dell'applicazione. L'autore usa questi dati soltanto per leggere la recensione, rispondere e correggere i difetti segnalati, in base al legittimo interesse a farlo (articolo 6, paragrafo 1, lettera f), del GDPR). Le consulta nel sito di Microsoft e non ne crea copie. Le recensioni e le risposte pubbliche sono visibili a tutti e restano nello Store per il tempo e secondo le regole stabiliti da Microsoft.

**Richieste di assistenza.** Se l'utente scrive all'autore, valgono le regole seguenti.

| Aspetto | Regola |
|---|---|
| Dati trattati | Indirizzo di posta e contenuto dei messaggi inviati all'autore |
| Finalità | Rispondere e, se necessario, correggere i difetti segnalati |
| Base giuridica | Richieste di chi usa o intende usare l'applicazione: articolo 6, paragrafo 1, lettera b), del GDPR. Altri casi: legittimo interesse a rispondere a chi scrive e a correggere i difetti, lettera f) |
| Conservazione | Al massimo 12 mesi dall'ultima risposta, o meno se l'utente chiede prima la cancellazione |
| Fornitore del servizio di posta | Google (Gmail), che ospita la casella dell'autore. Può trattare i dati anche fuori dall'Unione europea, secondo la propria [informativa](https://policies.google.com/privacy?hl=it) e con le [garanzie per i trasferimenti](https://policies.google.com/privacy/frameworks?hl=it) che vi sono descritte |

Scrivere all'autore è facoltativo; senza un indirizzo, però, non è possibile ricevere risposta. Si prega di non inviare password né messaggi di altre persone. L'autore comunica i dati soltanto al fornitore indicato nella tabella e, se la legge lo impone, alle autorità. Non li vende, non prende decisioni automatizzate e non crea profili.

## 6. Il sito di INIBIXA Mail

Il sito non usa cookie, non raccoglie statistiche e non carica contenuti da altri siti. È ospitato da Cloudflare, che per mostrarne e proteggerne le pagine tratta l'indirizzo di rete e i dati tecnici di chi le visita. Lo fa per conto dell'autore, come responsabile del trattamento, in base a un [accordo sul trattamento dei dati](https://www.cloudflare.com/cloudflare-customer-dpa/). Per alcune finalità proprie, come la sicurezza della sua rete, agisce invece come titolare autonomo. Le finalità e i tempi di conservazione sono descritti nell'[informativa di Cloudflare](https://www.cloudflare.com/privacypolicy/). Per i trasferimenti fuori dall'Unione europea Cloudflare dichiara di aderire al quadro UE-USA per la protezione dei dati (*Data Privacy Framework*) e di applicare le clausole contrattuali standard, [descritte in questa pagina](https://www.cloudflare.com/trust-hub/gdpr/). L'autore non raccoglie e non conserva dati sulle visite. La base giuridica è il legittimo interesse a rendere disponibile il sito in modo sicuro (articolo 6, paragrafo 1, lettera f), del GDPR).

## 7. Diritti dell'utente

I diritti seguenti riguardano i dati che l'autore riceve, descritti ai punti 5 e 6. Per esercitarli basta scrivere al contatto indicato al punto 1; non costa nulla e l'autore risponde entro un mese. L'utente può chiedere:

- **accesso**: sapere se l'autore ha suoi dati e riceverne una copia;
- **rettifica**: correggere dati sbagliati o incompleti;
- **cancellazione**: far eliminare i propri dati;
- **limitazione**: far sospendere l'uso dei dati, per esempio mentre se ne verifica l'esattezza;
- **portabilità**: ricevere in un formato di uso comune i dati trattati in base all'articolo 6, paragrafo 1, lettera b).

**Diritto di opposizione.** Quando la base giuridica è il legittimo interesse, l'utente può opporsi al trattamento in ogni momento, per motivi legati alla sua situazione particolare. L'autore smette di usare quei dati, salvo che dimostri motivi legittimi cogenti che prevalgono sui diritti dell'utente, oppure che i dati servano per accertare, esercitare o difendere un diritto in sede giudiziaria.

**Reclamo.** L'utente può rivolgersi all'autorità di controllo del Paese in cui vive, in cui lavora o in cui ritiene sia avvenuta la violazione. In Italia è il [Garante per la protezione dei dati personali](https://www.garanteprivacy.it).

Per la posta, i diritti si esercitano presso il servizio che la ospita: l'autore non la riceve e non può consultarla, correggerla o cancellarla.

## 8. Accesso ai dati e cancellazione

L'utente consulta i propri dati direttamente nell'applicazione. La posta è disponibile anche sul sito del servizio che la ospita. I file sul disco sono cifrati e non sono leggibili fuori dall'applicazione.

Per cancellare i dati:

- **Un account**: Impostazioni › Account › Scollega. Rimuove da questo PC la posta, gli allegati e la password dell'account. Sul server non cambia nulla.
- **Tutti i dati**: Impostazioni › Lettura e privacy › Elimina tutti i dati. Va fatto **prima** di disinstallare l'applicazione, perché Windows ne rimuove i file ma non le voci in Gestione credenziali.
- **Un messaggio, definitivamente**: eliminandolo dal cestino viene rimosso anche dal server e quindi da tutti i dispositivi dell'utente.
- **L'autorizzazione di accesso**: si revoca dalla pagina dell'account Apple o Google, eliminando la password per le app, o dalla pagina dell'account Microsoft. L'applicazione non può farlo al posto dell'utente.

La cancellazione non riguarda ciò che si trova fuori dall'applicazione: file salvati o stampati, allegati ancora aperti con altri programmi e dati conservati dai servizi di posta. Su un disco SSD nessun programma può garantire che un dato cancellato non sia recuperabile con strumenti specializzati.

## 9. Minori

INIBIXA Mail non è rivolta ai bambini e non chiede l'età dell'utente.

## 10. Modifiche

Se una nuova versione dell'applicazione modifica quanto descritto qui, l'informativa viene aggiornata prima della pubblicazione di quella versione, con la nuova data.
