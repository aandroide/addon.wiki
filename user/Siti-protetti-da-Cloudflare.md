Alcuni canali hanno protezioni anti bot: prima di aprirsi mostrano una verifica come questa, che Kodi non può superare da solo.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/aandroide/addon/img/siti-protetti_verifica-pc.png" width="650" alt="Verifica di sicurezza vista dal browser del PC" />
  <br>
  <em>La verifica vista dal browser del PC</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/aandroide/addon/img/siti-protetti_verifica-android.png" width="350" alt="Verifica di sicurezza nell'app S4Me Assistant su Android" />
  <br>
  <em>La verifica nell'app S4Me Assistant su Android</em>
</p>

S4Me la supera con una di queste due app:

| Metodo | Cos'è | Quando sceglierlo |
|---|---|---|
| **FlareSolverr** | app per Windows e per Linux, parte e si chiude insieme a Kodi | usi Kodi su Windows o Linux a 64 bit |
| **S4Me Assistant** | app per Android (5.0 o successivo) | usi Kodi su Android, oppure hai un dispositivo Android sempre acceso nella stessa rete |
| **Entrambi** | S4Me prova prima FlareSolverr, poi l'app | vuoi un'alternativa se uno dei due non funziona |

---

### Prima configurazione
La prima volta che apri S4Me, dopo la domanda sulla videoteca, compare questa finestra. Compare una volta sola, e non se hai già configurato tutto.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/aandroide/addon/img/siti-protetti_domanda.png" width="600" alt="Domanda alla prima apertura" />
  <br>
  <em>Domanda alla prima apertura</em>
</p>

1. Scegli **Configura ora**. Con **Più tardi** non cambia nulla e puoi farlo dopo dalle impostazioni.
2. Scegli il metodo.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/aandroide/addon/img/siti-protetti_metodo.png" width="700" alt="Scelta del metodo" />
  <br>
  <em>Scelta del metodo</em>
</p>

---

### FlareSolverr su Windows
1. Scegli **Scarica**, oppure **Altra cartella** per decidere dove metterlo. Servono circa 400 MB da scaricare e 850 MB sul disco.
2. Attendi il messaggio "FlareSolverr è pronto".

Da quel momento si avvia e si chiude da solo insieme a Kodi.

> [!NOTE]
> Hai già FlareSolverr sul computer? Scegli **Altra cartella** e indica dove si trova: S4Me usa quello senza scaricarlo di nuovo.

### FlareSolverr su un altro computer o in Docker
Se sul tuo dispositivo non si può installare, per esempio su Android, S4Me chiede l'indirizzo di un FlareSolverr già attivo. Esempio: `http://192.168.1.10:8191/v1`

---

### S4Me Assistant con Kodi sullo stesso dispositivo Android
1. Scegli **Scarica** e conferma l'installazione. Se non parte da sola, apri il file `S4MeAssistant.apk` dal gestore file, nella cartella `Download/kodi_apk`.
2. Apri l'app: deve mostrare "Pronto e in funzione". Altrimenti premi **Avvia servizio**.
3. Concedi i permessi richiesti: visualizzazione sopra altre app e uso in background.

Se l'app è già sul dispositivo scegli **Già installata**.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/aandroide/addon/img/siti-protetti_app.png" width="350" alt="S4Me Assistant pronta" />
  <br>
  <em>L'app pronta, con l'indirizzo da scrivere in S4Me se Kodi è su un altro dispositivo</em>
</p>

### S4Me Assistant con Kodi su un computer
1. Scegli **QR code** e inquadralo con il dispositivo Android per scaricare l'app.
2. Installa l'app, aprila e concedi i permessi. I due dispositivi devono essere nella stessa rete.
3. In Kodi scegli **Indirizzo** e scrivi quello mostrato dall'app, per esempio `192.168.1.20:8787`.

> [!TIP]
> Se durante una ricerca l'app si apre con la casella della verifica, selezionala: con il telecomando spostati sulla casella e premi OK.

---

### Cambiare le scelte
Tutto si trova in `Impostazioni` > `S4Me Assistant`. Alcune voci compaiono solo dove servono.

* **Abilita bypass Cloudflare**: attiva o disattiva la funzione.
* **Metodo**: S4Me Assistant, FlareSolverr o Automatico (corrisponde a "Entrambi").
* **Indirizzo S4Me Assistant**: `127.0.0.1:8787` se l'app è sullo stesso dispositivo di Kodi.
* **Indirizzo di FlareSolverr**: da cambiare solo se è su un altro computer.
* **Apri S4Me Assistant**: apre l'app, anche se si trova su un altro dispositivo.
* **Test connessione**: controlla che il metodo scelto funzioni.
* **Elimina tutti i cookie (S4Me e app)**: cancella le verifiche salvate. Utile se un canale smette di aprirsi.
* **Scarica l'APK** e **Mostra QR code dell'APK**: per installare l'app.
* **Cartella di FlareSolverr**: dove si trova, o dove scaricarlo.
* **Installa FlareSolverr / Rimuovi FlareSolverr**: la voce cambia se è già presente.
* **Finestra di FlareSolverr**: nascosta o visibile.

---

### Se qualcosa non funziona
* **Un canale non si apre**: usa **Test connessione**, poi **Elimina tutti i cookie** e riprova.
* **FlareSolverr è bloccato**: di solito è un antivirus o un firewall. S4Me mostra quali file consentire.
* **L'app non risponde**: controlla che sia in funzione, che l'indirizzo sia giusto e che i due dispositivi siano nella stessa rete.
* **L'app si ferma da sola**: aprila e sistema l'uso della batteria.
* **Linux**: per installare FlareSolverr serve Xvfb (`sudo apt install xvfb`). Su Raspberry e Mac serve Docker.

> [!IMPORTANT]
> Nessun metodo supera tutte le verifiche: se un sito cambia protezione, il canale può smettere di funzionare per un po'.
