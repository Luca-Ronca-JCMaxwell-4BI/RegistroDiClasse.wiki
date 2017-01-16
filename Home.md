#Wiki del Registro Elettronico

##Richiesta del cliente

Siamo una piccola scuola (1 classe sola), e vorremmo trasformare il registro da cartaceo a elettronico. Il registro viene usato per il tracciamento e memorizzazione dei voti di ogni singolo studente. Vorremmo che ci fossero due tipologie distinte di utenti (studenti e professori). I professori hanno la possibilità di consultare le votazioni di tutta la classe per studente e per materia, mentre gli studenti solamente i propri voti per materia. Per entrambi i professori e studenti, per ogni materia, viene visualizzato la media della votazione di tutta la classe. Per entrambi professori e studenti, viene calcolata la media di tutti i voti di tutte le materie per ogni studente e viene indicato la stato: PROMOSSO o A RISCHIO DI BOCCIATURA (naturalmente nel caso l'utente sia uno studente, verrebbero visualizzati solo i dati che lo riguardano). Sarà necessario che i professori possano inserire le votazioni della loro materia. Ogni utente per poter accedere al registro dovrà inserire User Name e PASSWORD. Sarebbe bello, ma non necessario, anche una interfaccia grafica, ma solo se non costasse troppo, perché andrebbe benissimo un interfaccia a linea di comando (da terminale).

<p>Versione 1 avrà interfaccia utente da linea di comando.</p>
<p>Versione 2 avrà autenticazione con PASSWORD dell'utente.</p>
<p>Versione 3 (Opzionale) offrirà una interfaccia grafica.</p>

##Domande ulteriori per il cliente

<p>D1. Quanti utenti possono accedere al registro contemporaneamente?</p>
Nella classe c'e' solo un computer da cui accedere al registro, quindi un utente alla volta potrà accedere al registro.

##Specifiche ESTERNE

<p>E1. Registro Elettronico deve memorizzare in maniera non volatile le votazioni di ogni studente per ogni materia.</p>
<p>E2. Due tipologie distinte di utenti: studente e professore.</p>
<p>E3. Ogni utente studente può vedere la propria media, le proprie valutazioni e il proprio stato (Promosso/Rischio di bocciatura).</p>
<p>E4. Ogni utente professore può vedere i voti e le medie di tutti i gli utenti studente, può aggiungere voti della sua materia ed eventualmente toglierne e può vedere lo stato di ogni utente studente (Promosso/Rischio di bocciatura).</p>
<p>E5. Ogni utente avrà un proprio account con username e password.</p>
<p>E6. L’accesso può essere eseguito da un utente per volta.</p>

##Specifiche INTERNE

<p>I1. Il Registro Elettronico verrà realizzato usando JAVA come linguaggio di programmazione.</p>
<p>I2. I dati degli utenti verranno salvati su file.</p>
<p>I3. Al primo accesso, che sia un utente Studente o Professore, si dovrà inserire una password che sarà univoca. Successivamente la si può modificare con una propria password.</p>
<p>I4. Ci sarà un ulteriore utente di nome Admin, il quale solo gli sviluppatori di questo programma possono accedervi. L'Admin stabilisce inizialmente chi sono gli utenti studenti inserendo il nome e cognome e chi sono gli utenti professori inserendo nome, cognome e materia di insegnamento. Tutto ciò serve per questioni di sicurezza. </p>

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