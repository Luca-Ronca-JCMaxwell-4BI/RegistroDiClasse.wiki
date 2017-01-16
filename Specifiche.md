#Specifiche del progetto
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
<p>I3. Al primo accesso, che sia un utente Studente o Professore, si dovrà inserire una password che sarà univoca.</p> Successivamente la si può modificare con una propria password.</p>
<p>I4. Ci sarà un ulteriore utente di nome Admin, il quale solo gli sviluppatori di questo programma possono accedervi. L'Admin stabilisce inizialmente chi sono gli utenti studenti inserendo il nome e cognome e chi sono gli utenti professori inserendo nome, cognome e materia di insegnamento. Tutto ciò serve per questioni di sicurezza.</p>