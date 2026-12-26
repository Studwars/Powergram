<p align="center">
  <img src="icon.png" alt="PowerGram" width="96">
</p>
<h1 align="center">PowerGram</h1>
<p align="center">
  Fai crescere il tuo account Instagram con un telefono vero, dal tuo PC Windows.
</p>
<p align="center">
  <a href="../../releases/latest"><b>Scarica l'ultima versione</b></a> ·
  <a href="GUIDA.md"><b>Guida completa</b></a> (<a href="GUIDA.pdf">PDF</a>) ·
  <a href="LICENSE">Licenza d'uso</a>
</p>
<p align="center">
  <b>Italiano</b> · <a href="README.en.md">English</a>
</p>

---

PowerGram trova le persone interessate a quello che pubblichi e interagisce con loro al posto tuo: apre i profili, mette like, segue e, dopo qualche giorno, smette di seguire. Lo fa **comandando l'app ufficiale di Instagram su un telefono Android collegato al PC**, negli orari e con i limiti che scegli tu. Si usa tutto da una finestra, senza scrivere comandi.

![La finestra di PowerGram con tre account di esempio](immagini/panoramica.png)

## Perché un telefono vero

Il tuo account principale non passa da siti esterni né da app non ufficiali. Instagram riceve i tocchi dalla sua app, su un telefono reale, e PowerGram è studiato per usarla come farebbe una persona:

- fa pause di durata sempre diversa tra un'azione e l'altra;
- tocca ogni volta un punto diverso dei pulsanti e scorre con gesti sempre un po' diversi;
- scrive il testo un pezzo alla volta e si ferma a guardare foto e video;
- lavora solo in certe fasce orarie, che ogni giorno iniziano e finiscono a minuti diversi;
- si ferma tra un giro e l'altro e, di norma, se Instagram segnala un blocco.

Per questo è difficile distinguere la sua attività da quella di una persona. Difficile non vuol dire impossibile: leggi [Da sapere prima](#da-sapere-prima).

## Cosa fa

- **Interazione**: like, follow, storie e, se vuoi, commenti e messaggi.
- **Unfollow**: smette di seguire chi aveva seguito il bot, mai chi è nella tua whitelist.
- **Andatura**: scegli tra Tranquilla, Normale e Veloce, e PowerGram imposta da solo quanti follow, like e unfollow fare. Chi è esperto può decidere ogni numero.
- **Filtri**: scegli tu chi vale la pena contattare (numero di follower, post, lingua, parole nella biografia...).
- **Account di supporto**: uno o più account secondari cercano le persone giuste, così il principale non si espone per farlo. Possono lavorare anche senza telefono.
- **Blogger condivisi e candidati**: gli account da cui pescare il pubblico, con la resa di ognuno e i suggerimenti per trovarne di nuovi.
- **Statistiche**: crescita, attività di ogni giorno e quali fonti portano persone che ricambiano il follow.

## Requisiti

| | |
|---|---|
| **PC** | Windows 10 o 11, acceso mentre PowerGram lavora. Python non serve. |
| **Telefono** | Android 7 o superiore, con cavo USB, lingua in inglese e nessun blocco schermo. Il root non serve. |
| **Instagram sul telefono** | Versione collaudata: **300.0.0.29.110**. L'installazione guidata ti porta alla pagina da cui scaricarla. |
| **Browser** | Chrome o Edge, solo per il login degli account di supporto senza telefono. |
| **Internet** | Per installare, lavorare e verificare la licenza. Consigliati i **dati mobili** sul telefono e un **proxy 4G o 5G** per gli account senza telefono: [perché](GUIDA.md#la-connessione). |
| **Account Instagram** | Il tuo e, consigliato, almeno uno di supporto. |

## Installazione

1. Dalla pagina [Releases](../../releases/latest) scarica `PowerGram-<versione>-setup.exe`.
2. Aprilo e scegli la cartella: va bene `C:\PowerGram`. Evita Download e OneDrive.
3. Segui la procedura guidata: telefono, Instagram e primo account.
4. Apri PowerGram dall'icona sul desktop e continua con la **[guida completa](GUIDA.md)**.

**Aggiornare:** chiudi PowerGram, apri il nuovo setup e indica la stessa cartella. Account, impostazioni e cronologia restano.

### Se Windows blocca il file

Il programma non ha ancora una firma digitale, quindi Windows può mostrare «Windows ha protetto il PC».

1. Controlla di averlo scaricato da questa pagina.
2. Confronta la sua impronta SHA-256 con quella scritta nella release. In PowerShell, dalla cartella del file: `Get-FileHash .\PowerGram-*-setup.exe`
3. Se coincidono, premi **Ulteriori informazioni → Esegui comunque**.

Se compare un messaggio su un «criterio di controllo dell'applicazione», sul PC è attivo Smart App Control, che blocca i programmi non firmati. Per usare PowerGram andrebbe spento (Sicurezza di Windows → Controllo delle app e del browser), ma protegge tutto il PC: valuta tu se farlo.

## Prova e licenza

La prova è completa e dura **10 giorni**; comincia quando registri il computer, al primo avvio. Poi serve una licenza, che vale per un solo computer. Prezzi e durate sono nella pagina **Licenza** del programma. Non c'è rinnovo automatico.

Per verificare la licenza il programma invia il nome del PC, la versione, se è una macchina virtuale e tre impronte del computer da cui non si risale ai dati originali. Non invia niente dei tuoi account Instagram. L'informativa privacy completa si apre dalla pagina Licenza.

## Da sapere prima

- **Automatizzare un account viola i Termini d'uso di Instagram.** Può portare a limitazioni, sospensione o chiusura dell'account. PowerGram riduce il rischio, ma nessuno può garantire che non accada.
- **Gli account di supporto sono i più esposti.** Usa solo account che puoi permetterti di perdere, mai quello principale.
- **La prudenza conta più dello strumento.** Parti con numeri bassi e aumenta piano: la guida spiega come.
- PowerGram non è affiliato a Instagram o Meta, né approvato da loro.

## Licenza d'uso

PowerGram è un programma proprietario: scaricandolo e usandolo accetti il [contratto di licenza](LICENSE). Per farlo conoscere condividi il link a questa pagina, non il file. I componenti di altri autori inclusi nel programma sono elencati, con le loro licenze, in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

Questo repository contiene solo i download e la documentazione, non il codice sorgente.
