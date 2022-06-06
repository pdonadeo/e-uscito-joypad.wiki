# Introduzione

Questo tutorial non vuole essere esaustivo, piuttosto fungere da breve introduzione sulla compilazione del database per quel che concerne gli episodi di Joypad ed i giochi associati a ciascun episodio.

# Indice
1. [Decidere quale episodio compilare](https://github.com/pdonadeo/e-uscito-joypad/wiki/Breve-tutorial-su-come-compilare-il-database-degli-episodi#1-decidere-quale-episodio-compilare)
2. [Accesso alla scheda dell'episodio](https://github.com/pdonadeo/e-uscito-joypad/wiki/Breve-tutorial-su-come-compilare-il-database-degli-episodi#2-accesso-alla-scheda-dellepisodio)
3. [Prendere nota dei giochi e riportarli](https://github.com/pdonadeo/e-uscito-joypad/wiki/Breve-tutorial-su-come-compilare-il-database-degli-episodi#3-prendere-nota-dei-giochi-e-riportarli)
4. [Comunicazione dell'avanzamento](https://github.com/pdonadeo/e-uscito-joypad/wiki/Breve-tutorial-su-come-compilare-il-database-degli-episodi#4-comunicazione-dellavanzamento)


# Tutorial _step by step_

## 1. Decidere quale episodio compilare

Vai alla [pagina del wiki](https://github.com/pdonadeo/e-uscito-joypad/wiki/Stato-della-compilazione-dei-dati) e trova un episodio non ancora completato; gli episodi sono infatti tutti presenti ma generalmente mancano i collegamenti ai giochi di cui si è parlato.

## 2. Accesso alla scheda dell'episodio
Vai nel [retrobottega](https://db.euscitojoypad.it/), prendi un episodio, ed apri la scheda:

![screenshot_2022-06-06T11 03 36](https://user-images.githubusercontent.com/242049/172138860-140e7814-488b-4ddf-b813-50f464124888.png)
![screenshot_2022-06-06T11 04 25](https://user-images.githubusercontent.com/242049/172138893-e888d8cd-90bd-42b9-94cf-8bb8faf7456c.png)

## 3. Prendere nota dei giochi e riportarli

1. inizi ad ascoltare l'episodio: quando viene citato un gioco ti fermi e lo cerchi su [RAWG](https://rawg.io/): si tratta di un database molto completo contenente le schede di *quasi* tutti i giochi mai usciti. È possibile che non ci sia quel gioco: in questo caso salta quella citazione e scrivi qualcosa nel campo delle note dell'episodio, magari il nome e l'istante della citazione, per facilitare un lavoro successivo di raffinamento. Le note sono sopra: ![image](https://user-images.githubusercontent.com/242049/172165103-d7bc2677-5a29-4d33-b044-43a31b16d260.png)

2. poniamo che il titolo sia Death Strending: copia lo slug: ![screenshot_2022-06-06T11 09 44](https://user-images.githubusercontent.com/242049/172138906-df9f8bfa-7eda-4c99-a709-777a848c04ba.png)

3. nella scheda dell'episodio, in basso, trovi la lista dei giochi: devi aggiungere Death Strending:<br /> ![screenshot_2022-06-06T11 11 20](https://user-images.githubusercontent.com/242049/172138923-637a1e25-38a4-4dfa-8783-72a2091d9891.png)

4. si apre un popup dove devi mettere solo lo slug che hai appena copiato da RAWG e salvare il gioco, senza fare altro:<br/> ![screenshot_2022-06-06T11 12 35](https://user-images.githubusercontent.com/242049/172138929-fa5ed9bc-c344-4a66-b019-0683bdde067a.png)<br /> tutti gli altri dati della scheda vengono presi da quel sito in automatico, usando lo slug. Se il gioco fosse già presente quando salvi il database ti darà un errore. In questo caso chiudi il popup e seleziona dal drop down il gioco:<br /> ![image](https://user-images.githubusercontent.com/242049/172166381-bb9df1b4-102b-4eb6-a471-93e462d54537.png)

5. Ora devi aggiungere le informazioni di contesto:<br /> ![screenshot_2022-06-06T11 15 36](https://user-images.githubusercontent.com/242049/172138940-c54c5f17-8589-4674-a502-332f54aa8fa8.png)<br /> ovvero: l'istante in cui è stato citato (ora:minuti:secondi)<br /> ![screenshot_2022-06-06T11 18 04](https://user-images.githubusercontent.com/242049/172138947-a7fafe57-1b6b-4e9f-869c-00de0a9479bb.png)<br /> chi ne ha parlato, anche "tutti" se non c'è uno speaker "principale":<br /> ![screenshot_2022-06-06T11 18 48](https://user-images.githubusercontent.com/242049/172138956-8864dae0-00e7-4632-aa5a-62dc51bffd92.png)<br /> ed infine la "tipologia" del discorso:<br /> ![screenshot_2022-06-06T11 19 18](https://user-images.githubusercontent.com/242049/172138963-c58d2e65-104c-43bd-b91b-0877febb5777.png)

6. Se per qualsiasi motivo (esempi: mancanza di tempo, oppure astio nei confronti di Bordone) non riesci a concludere l'episodio a cui stai lavorando lascialo scritto nelle note. In questo modo il prossimo che lo dovesse iniziare vedrebbe la tua nota "in lavorazione" e ne potrebbe iniziare un altro.


## 4. Comunicazione dell'avanzamento

Quando hai finito con l'episodio che hai iniziato sarebbe carino che lo comunicassi a tutti in [questo thread delle discussioni](https://github.com/pdonadeo/e-uscito-joypad/discussions/23), dedicato a questo scopo.

È consigliato che tu scriva due righe anche quando cominci, in modo che non più persone ci lavorino contemporaneamente.