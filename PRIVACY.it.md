# Informativa sulla privacy di INIBIXA Mail

[English](PRIVACY.md) · Italiano · [Español](PRIVACY.es.md)

Versione del 30 dicembre 2026, valida per INIBIXA Mail 1.7.0 e successive.

Autore e responsabile di questa informativa: Simone Donetto. Contatto: [inibixa.privacy@gmail.com](mailto:inibixa.privacy@gmail.com).

## In breve

INIBIXA Mail è un programma di posta per Windows. Lavora sul tuo PC e parla direttamente con i servizi di posta che colleghi. Non ha server propri, non mostra pubblicità e non raccoglie statistiche. L'autore non riceve la tua posta, le tue password o i tuoi indirizzi, e non può leggerli.

## Che cosa resta sul tuo PC

| Dato | Dove | Come è protetto |
|---|---|---|
| Messaggi, bozze, indirizzi, firme, impostazioni | Archivio dell'app | Cifrato |
| Allegati scaricati o da inviare | Cartella dell'app | Cifrati, uno per uno |
| Password degli account, consensi, chiave dei dati | Gestione credenziali di Windows | Da Windows, legati al tuo utente |
| Copie di sicurezza di account, bozze e posta in uscita | Cartella dell'app | Cifrate |
| Registro tecnico degli errori | Cartella dell'app | In chiaro, senza testi, indirizzi o password. Non viene mai inviato |

La cifratura protegge se qualcuno prende il disco o usa un altro utente del PC. Non protegge da chi usa il tuo stesso utente di Windows, né da un programma dannoso avviato da te.

Restano fuori dalla cifratura:

- un **allegato che apri** con un altro programma: sta in una cartella provvisoria fino alla chiusura dell'app;
- ciò che **salvi, stampi o copi** tu;
- le **notifiche**: di base dicono solo che c'è posta nuova. Se scegli di mostrare mittente e oggetto, passano a Windows, che può mostrarli anche a schermo bloccato e conservarli nel centro notifiche. Il testo del messaggio non c'è mai. Si cambia, o si spegne tutto, in Impostazioni › Notifiche. La scelta vale per le notifiche nuove: quelle già arrivate si tolgono dal centro notifiche;
- i file di lavoro del **motore web di Windows** (WebView2), che mostra i messaggi in modalità privata.

## Con chi comunica l'app

- **I servizi di posta che colleghi** (Apple, Google, Microsoft o un altro): per ricevere, inviare e ordinare la posta, sempre con una connessione cifrata. Ricevono ciò che ricevono da qualunque programma di posta, compreso il tuo indirizzo di rete. Mentre scrivi, la bozza si salva anche nella cartella Bozze del tuo account, prima dell'invio.
- **La pagina di accesso di Microsoft**, se colleghi un account Outlook, Hotmail o Live: entri lì, nel tuo browser, dove l'indirizzo che hai scritto è già pronto. L'app non vede mai la tua password: riceve l'indirizzo dell'account e un permesso per leggere e inviare la tua posta, e lo conserva in Gestione credenziali di Windows. Puoi toglierlo quando vuoi nella [pagina del tuo account Microsoft](https://microsoft.com/consent).
- **Il dominio del tuo indirizzo**, quando aggiungi un account di un servizio che l'app non conosce già: per trovare i server giusti chiede informazioni sulla parte dopo la chiocciola al servizio DNS usato dal tuo PC e prova a collegarsi a quel dominio, con connessioni cifrate. In questa ricerca non manda il tuo indirizzo completo né la password.
- **I siti che ospitano le immagini di un messaggio**, solo se scegli di mostrarle. Di base sono bloccate, perché dicono a chi scrive quando e da dove hai aperto il messaggio.
- **I siti dei collegamenti che apri**: si aprono nel tuo browser, che segue le sue regole.
- **Microsoft**: l'app si scarica e si aggiorna dal Microsoft Store. INIBIXA Mail è gratuita: non chiede pagamenti e non controlla licenze.

Windows, WebView2 e Microsoft Store sono di Microsoft e possono raccogliere dati per conto loro, secondo le loro informative. INIBIXA Mail chiede a Windows di non segnalare i suoi arresti anomali e spegne nel motore web il controllo degli indirizzi e l'invio dei file di errore.

Se chiudi la finestra, l'app può restare attiva accanto all'orologio e continuare a ricevere la posta. Si spegne in Impostazioni › Notifiche. L'avvio insieme a Windows è spento finché non lo scegli.

## Che cosa riceve l'autore

Dall'app, nulla. Dal Microsoft Store riceve dati riassuntivi su download, uso e recensioni. Microsoft può mostrargli anche segnalazioni tecniche di errore raccolte da Windows, se sul tuo PC sono attive: l'app chiede a Windows di non crearle.

Se scrivi all'autore per chiedere aiuto, usa il tuo indirizzo e ciò che gli mandi solo per risponderti. Cancella la conversazione entro 12 mesi dall'ultima risposta, o prima se glielo chiedi. Scrivere è una tua scelta: senza un indirizzo, però, non può risponderti. Non mandare password o messaggi altrui.

La casella dell'autore è ospitata da Google (Gmail), che tratta quei messaggi per fornire il servizio e può farlo anche fuori dall'Unione europea, secondo la sua [informativa](https://policies.google.com/privacy?hl=it) e con le [garanzie sui trasferimenti](https://policies.google.com/privacy/frameworks?hl=it) che vi descrive. L'autore non passa i tuoi dati ad altri e non prende decisioni automatiche né crea profili.

Base di questo trattamento: rispondere a chi usa o vuole usare l'app (articolo 6, paragrafo 1, lettera b, del Regolamento UE 2016/679) e, negli altri casi, il legittimo interesse a rispondere a chi scrive e a correggere i difetti segnalati (lettera f). Puoi chiedere accesso, correzione, cancellazione, limitazione, portabilità e opporti, scrivendo al contatto qui sopra. Puoi anche fare reclamo al [Garante per la protezione dei dati personali](https://www.garanteprivacy.it).

Per la posta che leggi e scrivi, i servizi che la ospitano trattano i dati secondo le loro informative.

## Come vedere i tuoi dati

Leggi tutto dall'app: posta, bozze, firme e impostazioni. La posta è anche sul sito del tuo servizio. I file su disco sono cifrati e fuori dall'app non si leggono.

## Come cancellare tutto

- **Un account**: Impostazioni › Account › Scollega. Toglie da questo PC la sua posta, i suoi allegati e la sua password. Sul server non cambia nulla.
- **Tutto**: Impostazioni › Lettura e privacy › Elimina tutti i dati. Fallo **prima** di disinstallare: Windows toglie i file dell'app, ma non le voci in Gestione credenziali.
- **Un messaggio per sempre**: eliminandolo dal cestino sparisce anche dal server, quindi da tutti i tuoi dispositivi.
- **L'autorizzazione**: elimina la password per le app dalla pagina del tuo account Apple o Google, o il permesso da quella del tuo account Microsoft. L'app non può farlo.

Su un disco SSD nessun programma può garantire che un dato cancellato non sia recuperabile con strumenti speciali.

## Minori

INIBIXA Mail non si rivolge ai bambini e non chiede l'età.

## Modifiche

Se una versione nuova cambia ciò che è scritto qui, questa pagina si aggiorna prima della sua uscita, con la data.
