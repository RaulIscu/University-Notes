Come si può anticipare dal nome, in questo corso verranno approfonditi i **linguaggi di programmazione**, partendo dalle basi e analizzandoli molto più teoricamente di quanto non si sia fatto finora. Per poter effettuare questa trattazione, occorre partire dal fulcro di un linguaggio, ossia dal suo **significato**.

La "**semantica**" è proprio la **disciplina che studia il significato di un linguaggio**, e nel caso specifico dei linguaggi di programmazione **la semantica può essere definita formalmente**: in altre parole, una semantica formale di un linguaggio ne costituisce una **specifica non ambigua**, che può essere uno strumento utile per un progettista e un ottimo punto di riferimento per un programmatore. La definizione di una semantica formale consente anche l'applicazione di strumenti matematici nello studio del linguaggio considerato, tra cui:
- la **sintesi di un programma** da una specifica formale (ad esempio, un UML), in modo da garantire lo sviluppo di software "corretto" ed, eventualmente, anche automatizzare la programmazione (è spesso possibile, ad esempio, generare automaticamente un compilatore o un interprete a partire da una specifica formale del linguaggio);
- l'**analisi di un programma**, ossia la verifica formale delle sue proprietà;
- lo **studio della correttezza di un compilatore**, sia in fase di traduzione che di ottimizzazione.

In particolare, per quest'ultimo punto, è necessario introdurre la nozione di "**equivalenza**" tra due programmi, nozione che può essere definita in vari modi: si possono considerare equivalenti due programmi che producono lo stesso risultato; alternativamente, si potrebbero considerare equivalenti due programmi se è possibile sostituire l'uno con l'altro senza produrre effetti "visibili".

## Vari tipi di semantica

La semantica non è unica, e può invece concentrarsi su diversi aspetti del linguaggio considerato.

##### Semantica statica

Nella matematica, **tutto** ciò che si utilizza nell'analisi, nelle dimostrazioni e nei calcoli **ha implicitamente un "tipo"**, anche se non ci si pensa spesso; proprio questa "tipizzazione" permette di chiarire meglio cosa si sta facendo, di direzionare meglio le proprie azioni in merito, e di evitare paradossi o altri tipi di errori.

Nel trattare i programmi come oggetti matematici, **una semantica formale deve dunque assegnare dei tipi al termine del linguaggio**. Sotto questo punto di vista, la semantica diventa una "**semantica statica**", ossia il **sistema dei tipi** di un determinato linguaggio, o in altre parole l'insieme delle regole che consentono di dare un tipo a espressioni, comandi, e altri costrutti di programmazione. Analogamente alla matematica, la determinazione dei tipi in un programma ha come scopo principale quello di **prevenire l'occorrenza di errori durante la sua esecuzione** (si pensi, ad esempio, all'applicazione di funzioni su parametri inappropriati, a un riferimento illegale alla memoria, o al tentativo di dividere un numero per 0).

Nei diversi linguaggi di programmazione esistenti sono stati adottati approcci diversi a questo problema. Le tre branche principali sono:
- i linguaggi "**esplicitamente tipati**", come **Pascal** o **Algol**;
- i linguaggi "**implicitamente tipati**", come **ML** o **Haskell**;
- i linguaggi "**non tipati**", come **LISP** o **Assembler**.

Per garantire comunque la sicurezza ed evitare l'insorgere di errori anche nei linguaggi non tipati, tipicamente essi prevedono dei **meccanismi di "type checking"**, o di **controllo dei tipi**, **dinamici**, ovvero eseguiti a tempo di esecuzione (è il caso di LISP, ad esempio).
___
##### Semantica dinamica

Se la [[LDP_01 - Introduzione#Semantica statica|semantica statica]] descrive il significato di un linguaggio o di un programma dal punto di vista dei tipi che lo compongono, la "**semantica dinamica**" svolge la medesima operazione **in base al comportamento del programma durante l'esecuzione**. Tale descrizione del significato del programma può essere **informale** (ma non necessariamente, per questo, imprecisa) oppure **formale**, sfruttando cioè nozioni e tecniche proprie della matematica e della logica.

Tradizionalmente, possiamo individuare **tre approcci alla semantica dinamica**:
- la "**semantica operazionale**";
- la "**semantica denotazionale**";
- la "**semantica assiomatica**".

Nella **semantica operazionale**, **il significato di un programma viene descritto da una relazione matematica tra i termini del linguaggio**, relazione che rappresenta una nozione di "**valutazione**".

[DISPENSE: pag. 6 - 7]
___