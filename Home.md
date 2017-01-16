#Wiki del Registro Elettronico

##Richiesta del cliente

Siamo una piccola scuola (1 classe sola), e vorremmo trasformare il registro da cartaceo a elettronico. Il registro viene usato per il tracciamento e memorizzazione dei voti di ogni singolo studente. Vorremmo che ci fossero due tipologie distinte di utenti (studenti e professori). I professori hanno la possibilità di consultare le votazioni di tutta la classe per studente e per materia, mentre gli studenti solamente i propri voti per materia. Per entrambi i professori e studenti, per ogni materia, viene visualizzato la media della votazione di tutta la classe. Per entrambi professori e studenti, viene calcolata la media di tutti i voti di tutte le materie per ogni studente e viene indicato la stato: PROMOSSO o A RISCHIO DI BOCCIATURA (naturalmente nel caso l'utente sia uno studente, verrebbero visualizzati solo i dati che lo riguardano). Sarà necessario che i professori possano inserire le votazioni della loro materia. Ogni utente per poter accedere al registro dovrà inserire User Name e PASSWORD. Sarebbe bello, ma non necessario, anche una interfaccia grafica, ma solo se non costasse troppo, perché andrebbe benissimo un interfaccia a linea di comando (da terminale).

<p>Versione 1 avrà interfaccia utente da linea di comando.</p>
<p>Versione 2 avrà autenticazione con PASSWORD dell'utente.</p>
<p>Versione 3 (Opzionale) offrirà una interfaccia grafica.</p>

##Domande ulteriori per il cliente

<p>D1. Quanti utenti possono accedere al registro contemporaneamente?</p>
Nella classe c'e' solo un computer da cui accedere al registro, quindi un utente alla volta potrà accedere al registro.

##Architettura

<p>Il programma <b>Registro Elettronico</b> avrà un macro blocco che si chiama RegistroElettronico, a sua volta sarà diviso in due blocchi "più piccoli" quello relativo agli utenti <b>Studenti</b> e relativo agli utenti <b>Professori</b>.</p>
<p>Il blocco RegistroElettronico è composto dai seguenti metodi:</p>
- CalcolaMedia;
</br>
- CalcolaStatoStudente;
</br>
<p>Il blocco Professori è composto dai seguenti metodi:</p>
- InserireVoti;
</br>
- TogliereVoti;
</br>