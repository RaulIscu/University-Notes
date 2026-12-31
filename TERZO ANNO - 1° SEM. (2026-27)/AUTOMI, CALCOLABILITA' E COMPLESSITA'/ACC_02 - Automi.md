Per poter affrontare nel dettaglio la teoria della computazione, partiamo dal modellare ciò su cui tale computazione avviene, ossia un computer. Naturalmente, analizzare teoricamente un computer effettivo risulterebbe fin troppo complesso, dunque in questi contesti si preferisce utilizzare dei cosiddetti "**modelli di computazione**". Un modello di computazione rappresenta, sostanzialmente, un'astrazione di un calcolatore, che può essere accurata in alcuni aspetti e meno in altri; per questo motivo, durante questo corso si vedranno diversi modelli di computazione, a seconda delle caratteristiche su cui ci si vorrà concentrare.

## Automi finiti

Il primo modello di computazione che andremo ad analizzare, il più semplice, è il cosiddetto "**automa finito**", chiamato anche "**macchina a stati finiti**". Un **automa finito** può essere utilizzato per **modellare un semplice computer** con una **quantità estremamente limitata di memoria**. 

Per comprendere al meglio questo concetto, vediamo un **esempio concreto** prima di arrivare alla definizione formale: supponiamo, ad esempio, di avere a che fare con il **sistema di controllo di una porta automatica di sola entrata**. Il suo compito è di aprirsi quando rileva una persona che sta per attraversarne la soglia, e di rimanere aperta abbastanza da permettere a tale persona di arrivare dall'altra parte. Per svolgere queste due mansioni, saranno necessari due sensori, per cui possiamo schematizzare questo esempio nel modo seguente:

![[automa_esempio.png]]

Ora, naturalmente il sistema che stiamo considerando può trovarsi solamente in uno di **due stati**: **`OPEN`** quando la porta è aperta, e **`CLOSED`** quando la porta è chiusa. Invece, per quanto riguarda i possibili **input** del sistema, ossia ciò che viene rilevato dai due sensori, essi sono 4: **`FRONT`** quando è rilevata una persona dal sensore anteriore, **`REAR`** quando è rilevata dal sensore posteriore, **`BOTH`** quando è rilevata da entrambi, e **`NEITHER`** quando nessuno dei due sensori rileva nulla. Il sistema di controllo **passa da uno stato all'altro in base all'input che riceve e allo stato in cui si trova quando lo riceve**: ad esempio, se si trova nello stato `CLOSED` e riceve input `NEITHER` o `REAR` rimane in tale stato; invece, se riceve l'input `FRONT`, la porta si apre e il sistema passa nello stato `OPEN`; se, poi, nello stato `OPEN` si riceve l'input `NEITHER`, la porta si chiuderà e si passerà allo stato `CLOSED`; e così via. Queste transizioni possono essere riassunte in quella che chiamiamo "**tabella delle transizioni di stato**", che riassume e schematizza tutti i possibili comportamenti del sistema in base a stato e input. Ad esempio, per l'esempio appena visto, una possibile tabella delle transizioni di stato è la seguente:

![[automa_esempio1.png]]

Ancora, tale sistema può essere formalizzato in modo più chiaro e immediato con un "**diagramma di stato**", come il seguente:

![[automa_esempio2.png]]

In base alle premesse appena fatte, se ad esempio il sistema ricevesse la sequenza di input `FRONT`-`REAR`-`NEITHER`-`FRONT`-`BOTH`-`NEITHER`-`REAR`-`NEITHER`, esso passerebbe attraverso la sequenza di stati `CLOSED`-`OPEN`-`OPEN`-`CLOSED`-`OPEN`-`OPEN`-`CLOSED`-`CLOSED`-`CLOSED`.

Ora, a partire da questo esempio, vediamo di generalizzare e di arrivare eventualmente a una definizione di automa finito. Prendiamo un altro automa generico, chiamato $M_{1}$ e definito dal seguente diagramma di stato:

![[automa_esempio3.png]]

I 3 nodi del diagramma sono detti "**stati**", e in questo esempio sono etichettati come $q_{1}$, $q_{2}$ e $q_{3}$. Tra questi, possiamo identificare $q_{1}$ come lo "**stato iniziale**" dell'automa, dato che presenta un arco entrante in esso ma non uscente da altri stati; al tempo stesso, possiamo identificare $q_{2}$ come lo "**stato accettante**", o "**stato finale**", dell'automa, dato che presenta un contorno doppio (uno stato accettante può apparire anche come un cerchio con l'interno colorato). Formalmente, infine, gli archi tra i vari stati si dicono "**transizioni**", e i valori annessi a ciascuna transizione sono i **valori di input** che la provocano.

In generale, **un automa finito prende in input una sequenza di simboli**, simboli che devono far parte di un **alfabeto $\Sigma$** (in questo esempio, l'alfabeto è $\Sigma=\{0,\,1\}$), e tali simboli vengono **letti uno alla volta, da sinistra verso destra**. Sono proprio tali simboli che, come nell'esempio della porta automatica, determinano le transizioni di stato dell'automa considerato. Ad esempio, se l'automa $M_{1}$ riceve in input la sequenza `1101`, avvengono le seguenti transizioni:
1. l'automa parte dallo stato iniziale $q_{1}$;
2. l'automa legge `1`, dunque effettua la transizione allo stato $q_{2}$;
3. l'automa legge `1`, dunque rimane nello stato $q_{2}$;
4. l'automa legge `0`, dunque effettua la transizione allo stato $q_{3}$;
5. l'automa legge `1`, dunque effettua la transizione allo stato $q_{2}$.

Ora, **tipicamente un automa produce un output**; in questo esempio, per semplicità, supponiamo che gli output possibili siano solamente due, `True` e `False`. L'output restituito dall'automa **dipende esclusivamente dall'ultimo simbolo letto in input**: se l'ultimo simbolo di input porta l'automa a trovarsi in uno stato finale, allora l'automa restituirà `True`, altrimenti restituirà `False`. Elaborando, ad esempio, sempre l'input `1101`, l'automa $M_{1}$ restituirà `True`, dato che al termine dell'elaborazione si troverà nello stato $q_{2}$. Un'analisi più approfondita dell'automa $M_{1}$ permette di mostrare che esso accetterà qualsiasi sequenza che termina con $1$, o anche qualsiasi sequenza che termina con un numero pari di $0$ dopo l'ultimo $1$.

Forniamo, a questo punto, una **definizione formale di automa finito**:

> Un **automa finito**, o "**DFA**" (Deterministic Finite-State Automaton), è una tupla $(Q,\,\Sigma,\,\delta,\,q_{0},\,F)$, dove:
> - **$Q$** è un insieme finito chiamato "**insieme degli stati**";
> - **$\Sigma$** è un insieme finito chiamato "**alfabeto**";
> - **$\delta:Q\times\Sigma\to Q$** è una "**funzione di transizione**";
> - **$q_{0}\in Q$** è lo **stato iniziale**;
> - **$F\subseteq Q$** è l'**insieme degli stati accettanti**.

Da questa definizione formale, possiamo anche capire meglio il comportamento di un automa finito in eventuali casi limite: ad esempio, porre $F=\emptyset$ è tranquillamente consentito, il che implica che **un automa finito può non avere stati accettanti**. 

Chiariamo, a questo punto, anche il concetto di "funzione di transizione", non analizzato concretamente finora: la funzione $\delta$ associa a una tupla costituita da uno stato e un simbolo un nuovo stato, dunque in parole povere **definisce le transizioni dell'automa finito considerato**, specificando esattamente uno stato successivo per ogni possibile combinazione di uno stato e un simbolo di input.

##### Linguaggi

Indicando con $\Sigma^{*}$ l'insieme di tutte le possibili sequenze di lunghezza $k\in\mathbb{N}$ di caratteri contenuti nell'alfabeto $\Sigma$, possiamo dire che **a ogni automa finito corrisponde un "linguaggio"**. Ma cos'è un linguaggio? Informalmente, possiamo vedere un linguaggio come un qualsiasi sottoinsieme $L$ dell'insieme $\Sigma^*$ (dunque, $L\subseteq \Sigma^*$); in particolare, indichiamo con $L(M)$ il **linguaggio riconosciuto dall'automa $M$**, che consiste nell'**insieme di tutte le sequenze di simboli accettate dall'automa $M$ considerato**. Indicando con $A$ tale insieme, scriviamo che:
$$L(M)=A$$
In questo contesto, si dice che "**$M$ riconosce $A$**", oppure che "**$M$ accetta $A$**". Se vogliamo fornire una definizione più rigorosa del linguaggio riconosciuto da un automa $M$, si dovrà definire la cosiddetta "**funzione di transizione estesa**", una variante $\delta^*$ della funzione di transizione $\delta$, che non cattura più un singolo "passo di computazione" ma più passi tutti assieme, senza particolare attenzione verso i passi intermedi. La firma della funzione è $\delta^*:Q\times \Sigma^*\to Q$, e può essere definita ricorsivamente nel modo seguente:
$$\begin{cases} \delta^*(q,\,\epsilon)=\delta(q,\,\epsilon)\\ \delta^*(q,\,ax)=\delta^*(\delta(q,\,a),\,x) \end{cases}$$
dove $\epsilon$ rappresenta la stringa vuota, $a\in \Sigma$ un singolo simbolo e $x\in \Sigma^*$ una stringa di simboli. Data tale definizione, il linguaggio riconosciuto da un DFA $M$, ossia $L(M)$, può essere definito come segue:
$$L(M)=\{x\in\Sigma^*\,|\,\delta^*(q_{0},\,x)\in F\}$$
Nel caso in cui un determinato automa non accetti alcuna sequenza in input, esso riconoscerà comunque un linguaggio $L$, semplicemente corrispondente all'insieme vuoto ($L(M)=\emptyset$).
___
##### Esempi di automi finiti

Riprendiamo l'automa visto in precedenza, $M_{1}$, che ricordiamo essere definito da tale diagramma di stato:

![[automa_esempio4.png]]

Cerchiamo di formalizzare $M_{1}$ sulla base della definizione appena data. Costruiamo dunque la tupla $(Q,\,\Sigma,\,\delta,\,q_{0},\,F)$:
- $Q$ è l'insieme degli stati di $M_{1}$, dunque sarà $\{q_{1},\,q_{2},\,q_{3}\}$;
- $\Sigma$ è l'alfabeto della sequenza presa in input, dunque sarà $\{0,\,1\}$;
- $\delta$ è una funzione definibile, in questo esempio, dalla seguente tabella:

|         | 0       | 1       |
| :-----: | ------- | ------- |
| $q_{1}$ | $q_{1}$ | $q_{2}$ |
| $q_{2}$ | $q_{3}$ | $q_{2}$ |
| $q_{3}$ | $q_{2}$ | $q_{2}$ |

- lo stato iniziale di $M_{1}$ è $q_{1}$;
- l'insieme $F$ è costituito da un solo stato, ossia $\{q_{2}\}$.

Per quanto riguarda il linguaggio riconosciuto da $M_{1}$, esso è:
$$L(M_{1})=\{w\,|\,w\text{ contiene almeno un } 1\text{ e un numero pari di } 0\text{ segue l'ultimo }1\}$$

Andiamo avanti, e vediamo un nuovo esempio $M_{2}$ di automa finito, identificato dal seguente diagramma:

![[automa_esempio5.png]]

In questo caso, abbiamo:
- $Q=\{q_{1},\,q_{2}\}$;
- $\Sigma=\{0,\,1\}$;
- $\delta$ è definita dalla seguente tabella:

|         | 0       | 1       |
| :-----: | ------- | ------- |
| $q_{1}$ | $q_{1}$ | $q_{2}$ |
| $q_{2}$ | $q_{1}$ | $q_{2}$ |

- lo stato iniziale è $q_{1}$;
- $F=\{q_{2}\}$.

In questo caso, provando vari input, è facile convincersi che $M_{2}$ accetta tutte le sequenze di simboli che terminano con un $1$, il che vuol dire che:
$$L(M_{2})=\{w\,|\,w\text{ termina con un }1\}$$

Passiamo a un altro esempio, con l'automa finito $M_{3}$:

![[automa_esempio6.png]]

Notiamo subito, ad occhio, che $M_{3}$ è quasi identico a $M_{2}$, con la sola eccezione che $F=\{q_{1}\}$, dunque troviamo un caso particolare in cui lo stato iniziale è anche lo stato finale dell'automa. Data questa particolarità, possiamo subito affermare con certezza che $M_{3}$ accetta la stringa vuota $\epsilon$. Oltre a ciò, si può osservare che $M_{3}$ accetta tutte le sequenze che terminano con uno $0$, dunque abbiamo che:
$$L(M_{3})=\{w\,|\,w\text{ è la stringa vuota }\epsilon\text{ oppure termina con uno 0}\}$$

Vediamo un ultimo esempio, con l'automa $M_{4}$:

![[automa_esempio7.png]]

In questo caso, si ha $Q=\{q_{0},\,q_{1},\,q_{2}\}$ e $\Sigma=\{(RESET),\,0,\,1,\,2\}$, con $q_{0}$ come stato iniziale e stato accettante. Seppur possa sembrare particolarmente complessa rispetto agli esempi visti finora, si tratta di un automa che svolge una mansione molto semplice: conserva al suo interno la somma parziale dei simboli che legge in input, modulo $3$ (se $M_{4}$ si trova in $q_{0}$ tale somma vale $0$, se si trova in $q_{1}$ tale somma vale $1$, e così via), e ogni volta che riceve il simbolo $(RESET)$ riporta il conto a $0$. Con questo chiarimento, diventa palese che $M_{4}$ accetta tutte le sequenze che risultano in una somma che è multipla di $3$.
___
##### Definizione formale di computazione

Finora, ci siamo occupati di definire, informalmente e poi formalmente, gli automi finiti, ma non abbiamo veramente fatto lo stesso per la **computazione**, la mansione effettivamente svolta da un automa.

Prima di fare ciò, introduciamo un concetto importante: la "**configurazione**". Formalmente, essa è una **coppia in $Q\times \Sigma^*$**, dunque una tupla $(q,\,x)$ contenente uno stato e una stringa di simboli; in parole povere, essa viene utilizzata per fornire una **"fotografia" dell'automa in un determinato momento**, dato che $q$ sarà lo stato corrente dell'automa, mentre $x$ sarà la porzione della sequenza di simboli di input che deve ancora essere letta e processata dall'automa. In particolare, la configurazione $(q_{0},\,w)$, dove $q_{0}$ è lo stato iniziale dell'automa e $w$ è l'intera sequenza di input, viene detta "**configurazione iniziale**". Ora, definire la configurazione ci permette di fare passi avanti verso la formalizzazione della computazione, dato che avere a disposizione le varie fotografie dei passi di computazione, insieme alla funzione di transizione $\delta$, ci permette di **mettere in relazione le varie configurazioni**: se l'automa $M$ si trova nella configurazione $(q,\,ax)$, e $\delta$ impone che leggere $a$ nello stato $q$ porti l'automa nello stato $p$, allora si sa già che la prossima configurazione di $M$ sarà proprio $(p,\,x)$. Formalmente, questo passaggio viene indicato con il simbolo di "**produzione**", ossia:
$$(q,\,ax)\,\vdash_{M}\,(p,\,x)$$
relazione che, per quanto detto finora, vale se e solo se $\delta(q,\,a)=p$. Ora, così come abbiamo esteso la funzione di transizione $\delta$ in $\delta^*$, è ugualmente possibile estendere la relazione $\vdash_{M}$ in $\vdash_{M}^*$. Anche in questo caso, converrà farlo in modo ricorsivo, dunque:
$$\begin{cases} (q,\,x)\,\vdash_{M}^*\,(q,\,x) \\ \text{se }(q,\,aby)\vdash_{M}(p,\,by)\text{ e }(p,\,by)\vdash_{M}(r,\,y),\text{ allora }(q,\,aby)\vdash_{M}^*(r,\,y) \end{cases}$$
Secondo questa definizione formale, **la relazione $\vdash_{M}^*$ è riflessiva e transitiva**.

Di seguito, dunque, forniamo una **definizione formale del concetto di "computazione"**:

> Sia $M=(Q,\,\Sigma,\,\delta,\,q_{0},\,F)$ un automa finito, e sia $w$ una stringa dove ogni elemento è un simbolo dell'alfabeto $\Sigma$. Si dice che "**$M$ accetta $w$**" se e solo se vale la relazione:
> $$(q_{0},\,w)\,\vdash_{M}^*\,(q,\,\epsilon)$$
> con $q\in F$, o alternativamente se $\delta^*(q_{0},\,w)\in F$.

Non volendo utilizzare la relazione $\vdash_{M}^*$, è possibile fornire anche una **definizione alternativa**:

> Sia $M=(Q,\,\Sigma,\,\delta,\,q_{0},\,F)$ un automa finito, e sia $w=w_{1}w_{2}\dots w_{n}$ una stringa dove ogni elemento $w_{i}$ è un simbolo dell'alfabeto $\Sigma$. Si dice che "**$M$ accetta $w$**" se esiste una sequenza di stati $r_{0},\,r_{1},\,\dots,\,r_{n}$ in $Q$ tale per cui:
> 1. $r_{0}=q_{0}$;
> 2. $\delta(r_{i},\,w_{i\,+\,1})=r_{i\,+\,1}$ per $i=0,\,1,\,\dots,\,n-1$;
> 3. $r_{n}\in F$.

In altre parole, la prima condizione impone che l'automa parta dallo stato iniziale $q_{0}$, la seconda che l'automa passi da uno stato all'altro seguendo seguendo la sua funzione di transizione $\delta$, e la terza che lo stato di arrivo definito dalla sequenza presa in input sia uno stato accettante.

Forniamo, a questo punto, anche un'altra definizione, quella di "**linguaggio regolare**".

> Un linguaggio è detto "**linguaggio regolare**" se esiste un automa finito che lo riconosce. Formalmente, indichiamo l'insieme dei linguaggi regolari con $REG$, dove:
> $$REG=\{L\subseteq \Sigma^*\,|\,\exists\,M\text{ tale che }L(M)=L\}$$

In questo contesto, è chiaro che i vari linguaggi visti negli esempi del [[ACC_02 - Automi#Esempi di automi finiti|paragrafo precedente]], ossia:
$$\begin{align} &L(M_{1})=\{w\,|\,w\text{ contiene almeno un } 1\text{ e un numero pari di } 0\text{ segue l'ultimo }1\} \\&L(M_{2})=\{w\,|\,w\text{ termina con un }1\} \\&L(M_{3})=\{w\,|\,w\text{ è la stringa vuota }\epsilon\text{ oppure termina con uno 0}\} \\&L(M_{4})=\{w\,|\,\text{la somma dei simboli in }w\text{ è }0\text{ mod }3,\text{ con }(RESET)\text{ che riporta la somma a }0\} \end{align}$$
sono tutti linguaggi regolari, dato che tutti sono riconosciuti da un automa finito. Vedremo, in seguito, che **[[ACC_02 - Automi#Linguaggi non regolari|non tutti i linguaggi sono regolari]]**, e ne esistono molti che non possono essere riconosciuti da un automa.
___
##### Progettare un automa finito

Ora che siamo perfettamente coscienti di cosa sia un automa finito, delle componenti che lo caratterizzano, e del concetto di linguaggio, dovremmo avere tutti gli strumenti per essere in grado di **progettare un automa finito che riconosca un determinato linguaggio**. Per fare ciò, nonostante non ci siano formule immediate o metodi infallibili, è comunque possibile seguire alcune linee guida e consigli, che sicuramente facilitano molto la progettazione.

Innanzitutto, può essere utile approcciarsi al problema **immedesimandosi nell'automa da progettare**: in altre parole, conviene immaginare di dover analizzare l'input in prima persona, in modo da capire meglio se la stringa di simboli vista finora appartiene al linguaggio che si vuole riconoscere. Per prendere queste decisioni, occorre capire **cosa è utile ricordare della stringa letta**: sarà, infatti, pressoché impossibile ricordarla tutta (data la finitezza della memoria di un automa finito), e ciononostante risulterebbe in soluzioni incredibilmente complesse, inefficienti e poco eleganti. Le informazioni necessarie da ricordare dipendono dal linguaggio, dunque sarà nostro compito reinterpretare la definizione del linguaggio fornito, in modo da identificarne le caratteristiche fondamentali e osservarle nell'automa.

Vediamo un esempio, in modo da concretizzare quanto detto finora. Supponiamo di avere l'alfabeto $\Sigma=\{0,\,1\}$, e il linguaggio:
$$L=\{w\,|\,w\text{ contiene un numero dispari di 1}\}$$
e di voler costruire un automa finito $E_{1}$ che riconosca il linguaggio $L$. Naturalmente, supponendo di ricevere in input, un simbolo per volta, una qualsiasi sequenza di $0$ e $1$, non sarà necessario (né possibile) ricordare l'intera sequenza per verificarne la validità, ma basterà tenere traccia dell'unica informazione fondamentale: la parità o disparità del numero di $1$. Per memorizzare questa informazione, utilizziamo un meccanismo molto semplice: se viene letto un $1$, la risposta viene cambiata (ovviamente, se finora abbiamo letto un numero pari di $1$ e ne leggiamo un altro, tale numero diventerà dispari, e viceversa); se viene letto uno $0$, la risposta rimane invariata.

Siamo arrivati, dunque, a un ragionamento semplice e diretto che ci permette di memorizzare l'informazione richiesta. Ma come possiamo applicare questa conoscenza per progettare $E_{1}$? Per fare ciò, bisogna **rappresentare le informazioni memorizzate come una lista finita di possibilità**, che diventeranno l'insieme finito degli stati dell'automa. Nel nostro esempio, le possibilità sono due, ossia:
- la stringa letta finora ha un numero pari di $1$;
- la stringa letta finora ha un numero dispari di $1$.

Dunque, assegnando uno stato per ciascuna di queste possibilità (ad esempio, $q_{\text{even}}$ per la prima e $q_{\text{odd}}$ per la seconda), cominciamo ad abbozzare il nostro automa $E_{1}$:

![[automa_esempio8.png]]

A questo punto, definiamo le transizioni che collegano questi stati, e fare ciò sarà facile dato che abbiamo già definito, in precedenza, il ragionamento da seguire per memorizzare l'informazione desiderata: a prescindere dallo stato in cui ci troviamo, ricevere in input un $1$ porterà l'automa a cambiare stato, mentre ricevere uno $0$ lascerà lo stato invariato. Dunque:

![[automa_esempio9.png]]

Ora rimangono da definire solo lo stato iniziale e l'insieme degli stati accettanti. Lo stato iniziale corrisponderà alla possibilità associata all'aver letto la stringa vuota $\epsilon$, dunque nel nostro esempio con l'aver letto $0$ volte un $1$, e dato che consideriamo $0$ come un numero pari lo stato iniziale sarà $q_{\text{even}}$. Per quanto riguarda gli stati accettanti, per la definizione del linguaggio l'unico stato accettante dovrà necessariamente essere $q_{\text{odd}}$, per cui l'automa $E_{1}$ assume la seguente forma:

![[automa_esempio10.png]]

Vediamo un altro esempio, leggermente più complesso. Supponiamo di avere nuovamente lo stesso alfabeto $\Sigma=\{0,\,1\}$, e di voler progettare un automa finito $E_{2}$ che riconosca il linguaggio:
$$L=\{w\,|\,w\text{ contiene al suo interno la sotto-stringa }001\}$$
Il nostro obiettivo, nel leggere la stringa un simbolo alla volta, sarà dunque memorizzare se, finora, abbiamo letto la sotto-stringa di simboli $001$, e per fare ciò sarà utile memorizzare anche le "possibilità intermedie" che devono verificarsi prima del nostro obiettivo, ossia:
- la lettura di uno $0$;
- la lettura di $00$;
- la lettura di $001$.

Il ragionamento, in poche parole, è questo: inizialmente, si ignorano tutti gli $1$ che vengono letti nell'input; non appena si legge uno $0$, memorizziamo tale evento e leggiamo il simbolo successivo; se leggiamo un altro $0$, memorizziamo di aver letto $00$ e leggiamo il simbolo successivo, mentre se leggiamo un $1$ torniamo allo stato iniziale; infine, se leggiamo un $1$ dopo due $0$, sappiamo che la stringa contiene la sotto-stringa $001$, dunque in seguito a ciò qualsiasi input non cambierà questa certezza. La lista delle possibilità può essere tradotta nei seguenti 4 stati:
- non si è ancora visto lo $0$ iniziale della sotto-stringa;
- si è visto il primo $0$ della sotto-stringa;
- si è visto il secondo $0$ della sotto-stringa;
- si è visto l'$1$ finale della sotto-stringa.

Con le considerazioni fatte, possiamo costruire l'automa finito $E_{2}$:

![[automa_esempio11.png]]
___
## Operazioni regolari

Una volta visti nel dettaglio gli [[ACC_02 - Automi#Cos'è un automa finito?|automi finiti]], e approfondito il concetto di [[ACC_02 - Automi#Linguaggi|linguaggio]] e di [[ACC_02 - Automi#Definizione formale di computazione|linguaggio regolare]], studiamo le loro **proprietà**. Nella teoria della computazione, i linguaggi sono gli "oggetti di base", e abbiamo a disposizione vari strumenti per gestirli e modificarli. 

Definiamo, per prima cosa, alcune operazioni chiamate "**operazioni regolari**", e usiamole per studiare le proprietà dei linguaggi regolari.

> Siano $A$ e $B$ due linguaggi, possiamo definire le seguenti **operazioni regolari**:
> - **unione**, indicata dal simbolo $\cup$ e definita formalmente come $A\cup B=\{x\,|\,x\in A\,\lor\,x\in B\}$;
> - **intersezione**, indicata dal simbolo $\cap$ e definita formalmente come $A\cap B=\{x\,|\,x\in A\,\land\,x\in B\}$;
> - **complemento**, indicata dal simbolo $\overline{}$ e definita formalmente come $\overline{A}=\{x\,|\,x\not\in A\}$;
> - **concatenazione**, indicata dal simbolo $\circ$ e definita formalmente come $A\circ B=\{xy\,|\,x\in A\,\land\,y\in B\}$;
> - **potenza**, definita formalmente in modo ricorsivo come
>$$\begin{cases} L^0=\{\epsilon\}\\L^{n+1}=L^n \circ L\,\,\,\,\,\,\,\,\,\,\text{per }n\ge 0 \end{cases}$$
> - **star**, indicata dal simbolo $^*$ e definita formalmente come $A^*=\{x_{1}x_{2}\dots x_{k}\,|\,k\ge 0,\,\text{ogni }x_{i}\in A\}$.

In altre parole, presi due linguaggi $A$ e $B$: l'operazione di unione $A\cup B$ definisce un nuovo linguaggio che include **tutte le stringhe contenute almeno in uno dei due linguaggi operandi**; l'operazione di intersezione definisce un nuovo linguaggio che include **tutte le stringhe contenute in entrambi i linguaggi operandi**; l'operazione di complemento definisce un nuovo linguaggio che include **tutte le stringhe non contenute nel linguaggio operando**; l'operazione di concatenazione definisce un nuovo linguaggio che include **le stringhe generate anteponendo una stringa di $A$ a una stringa di $B$ in tutti i modi possibili**; l'operazione di potenza definisce un nuovo linguaggio che include **le stringhe generate concatenando il linguaggio con sé stesso $n$ volte**; l'operazione star definisce un nuovo linguaggio che include **tutte le possibili concatenazioni di stringhe di $A$**. In particolare, l'operazione star può anche essere vista come un'unione di potenze, infatti:
$$L^*\,=\,\bigcup_{n\,\ge\,0}L^n\,=\,\{\epsilon\}\cup L\cup L^2\cup \,\dots$$
Sarà utile, in questo contesto, definire anche il concetto di "**chiusura rispetto a un'operazione**".

> Una classe di oggetti si dice **"chiusa" rispetto a un'operazione** se l'applicazione di tale operazione agli elementi della classe restituisce sempre un oggetto appartenente alla stessa classe.

Data questa definizione, vogliamo dimostrare che **i linguaggi regolari sono chiusi rispetto a tutte e sei le operazioni regolari**.

##### Dimostrazione della chiusura rispetto all'unione

Iniziamo con l'operazione di **unione**. Vogliamo dimostrare che, **avendo due linguaggi regolari $A_{1}$ e $A_{2}$, anche l'unione $A_{1}\cup A_{2}$ definisce un linguaggio regolare**. L'idea di fondo è questa: poiché $A_{1}$ e $A_{2}$ sono entrambi regolari, sappiamo che esiste un automa finito $M_{1}$ che riconosce $A_{1}$, e un altro automa $M_{2}$ che riconosce $A_{2}$, dunque vogliamo costruire, a partire da $M_{1}$ e $M_{2}$, un terzo automa finito $M$ che riconosca l'unione $A_{1}\cup A_{2}$; in altre parole, l'automa $M$ dovrà accettare qualsiasi input che verrebbe accettato da $M_{1}$ o da $M_{2}$. Un possibile approccio è fare in modo che $M$ simuli sia $M_{1}$ che $M_{2}$ sull'input che riceve, e accettare quest'ultimo se almeno una tra queste due simulazioni lo accettano. Queste simulazioni, però, devono avvenire contemporaneamente, dato che l'input non può essere letto per una di esse, riavvolto e poi riletto per l'altra. Dunque, immedesimandoci in $M$, le informazioni che dovremo memorizzare relativamente alle due simulazioni sono semplicemente lo stato in cui $M_{1}$ e $M_{2}$ si troverebbero se avessero letto l'input fino a quel punto: in altre parole, quella che deve essere memorizzata è sostanzialmente una coppia di stati. Supponendo che $M_{1}$ abbia $k_{1}$ stati, e che $M_{2}$ abbia $k_{2}$ stati, il numero delle possibili coppie di stati, ossia il numero di stati effettivi di $M$, sarà pari a $k_{1}\cdot k_{2}$. Per quanto riguarda gli stati accettanti di $M$, essi saranno tutti quelli relativi a una coppia di stati tale per cui $M_{1}$ o $M_{2}$ si trova in uno stato accettante. 

Cerchiamo quindi di formalizzare quanto detto finora. Supponiamo, dati i due linguaggi $A_{1}$ e $A_{2}$, che $M_{1}=(Q_{1},\,\Sigma,\,\delta_{1},\,q_{1},\,F_{1})$ riconosca $A_{1}$ e che $M_{2}=(Q_{2},\,\Sigma,\,\delta_{2},\,q_{2},\,F_{2})$ riconosca $A_{2}$, e costruiamo l'automa $M=(Q,\,\Sigma,\,\delta,\,q_{0},\,F)$ che riconosca l'unione $A_{1}\cup A_{2}$. In base a quanto detto:
- $Q=\{(r_{1},\,r_{2})\,|\,r_{1}\in Q_{1}\,\land\,r_{2}\in Q_{2}\}$, che è del resto un altro modo per denotare il prodotto cartesiano degli insiemi $Q_{1}$ e $Q_{2}$ (indicabile anche come $Q_{1}\times Q_{2}$), ossia l'insieme di tutte le coppie possibili di stati, dove il primo appartiene all'automa $M_{1}$ e il secondo a $M_{2}$;
- $\Sigma$ sarà lo stesso alfabeto di $M_{1}$ e $M_{2}$, condizione che assumiamo per semplicità ma non necessaria per la dimostrazione (anche se i due automi operandi hanno due alfabeti $\Sigma_{1}$ e $\Sigma_{2}$ diversi, valgono pressoché le stesse considerazioni, ponendo però $\Sigma=\Sigma_{1}\cup \Sigma_{2}$);
- $\delta$ è definita come una funzione ricevente, in input, uno stato di $M$ (ossia una coppia $(r_{1},\,r_{2})$ di stati di $M_{1}$ e $M_{2}$) e un simbolo, e restituente lo stato successivo di $M$, dunque
$$\delta((r_{1},\,r_{2}),\,a)=(\delta_{1}(r_{1},\,a),\,\delta_{2}(r_{2},\,a))$$
- $q_{0}$ sarà lo stato coincidente con la coppia $(q_{1},\,q_{2})$;
- $F$ consiste nell'insieme delle coppie $(r_{1},\,r_{2})$ in cui o $r_{1}$ o $r_{2}$ è uno stato accettante, dunque
$$F=\{(r_{1},\,r_{2})\,|\,r_{1}\in F_{1}\,\lor\,r_{2}\in F_{2}\}\,\,\,\,\,\,\,\,\,\,\text{oppure}\,\,\,\,\,\,\,\,\,\,F=(F_{1}\times Q_{2})\cup(F_{2}\times Q_{1})$$

Siamo riusciti, così, a costruire un automa $M$ che riconosce l'unione dei due linguaggi regolari generici $A_{1}$ e $A_{2}$ in modo relativamente semplice. La correttezza di questa costruzione risulta evidente dal ragionamento informale esposto in precedenza, ma in situazioni più complesse potrebbero essere necessarie ulteriori discussioni o prove formali (tali prove, tendenzialmente, vengono esposte procedendo per **induzione**).

Altre dimostrazioni, ad esempio quelle relative a concatenazione o a intersezione, purtroppo non sono ugualmente immediate, e per effettuarle sarà necessario introdurre un nuovo concetto fondamentale: il "**[[ACC_02 - Automi#Non-determinismo|non-determinismo]]**".
___
## Non-determinismo

Il **non-determinismo** è un concetto che ha avuto un forte impatto sulla teoria della computazione, e che per certi versi la rivoluziona. Finora, nel parlare di [[ACC_02 - Automi#Cos'è un automa finito?|DFA]], ossia di automi a stati finiti deterministici, ogni passo della computazione seguiva in modo univoco dal passo precedente, dunque quando l'automa si trovava in un determinato stato e leggeva un simbolo in input, lo stato successivo era determinato in modo certo e univoco. È proprio qui che sta il "**determinismo**" dei DFA. La differenza nel non-determinismo sta proprio in come l'automa passa da uno stato all'altro: in un **NFA**, o **Non-Deterministic Finite-State Automaton**, a partire da un determinato stato e ricevendo un determinato input **si può transitare "non-deterministicamente" in un insieme di stati**.

In generale, **il non-determinismo rappresenta una generalizzazione del determinismo**, il che implica che **ogni DFA è anche un NFA**. Ciò detto, tipicamente un NFA presenta alcune caratteristiche peculiari, che non troviamo nei DFA. 

##### Definizione di NFA e differenze con i DFA

Per capire meglio di cosa si sta parlando, vediamo un esempio di NFA:

![[nfa_esempio.png]]

La prima differenza evidente sta nelle transizioni: in particolare, mentre in un DFA c'è sempre esattamente un arco di transizione uscente da ogni stato per ogni simbolo nell'alfabeto, **in un NFA uno stato può avere $0$, $1$ o più archi uscenti per ogni simbolo dell'alfabeto** (nel nostro caso, ciò avviene ad esempio in $q_{1}$, che presenta 2 archi uscenti per il simbolo $1$). Un'altra peculiarità sta proprio nei simboli associati a tali archi di transizione: mentre in un DFA non è prevista una transizione in corrispondenza della stringa vuota $\epsilon$ (se un DFA non riceve input, rimane nello stato corrente), **un NFA può avere archi di transizione relativi sia a simboli dell'alfabeto che a $\epsilon$** (d'ora in poi, chiameremo tali archi "**$\epsilon$-archi**"). Fatte queste considerazioni, possiamo in realtà già fornire una **definizione formale di NFA**:

>  Un **automa finito non-deterministico**, o "**NFA**" (Non-Deterministic Finite-State Automaton), è una tupla $(Q,\,\Sigma,\,\delta,\,q_{0},\,F)$, dove:
> - **$Q$** è un insieme finito chiamato "**insieme degli stati**";
> - **$\Sigma$** è un insieme finito chiamato "**alfabeto**";
> - **$\delta:Q\times(\Sigma\cup\epsilon)\to \mathcal{P}(Q)$** è una "**funzione di transizione**";
> - **$q_{0}\in Q$** è lo **stato iniziale**;
> - **$F\subseteq Q$** è l'**insieme degli stati accettanti**.

Si noti, dunque, che quasi tutte le componenti di un NFA sono definite identicamente a un [[ACC_02 - Automi#Cos'è un automa finito?|DFA]], tranne per la funzione di transizione $\delta$: in questo caso, $\delta$ include nei possibili simboli in input la stringa vuota $\epsilon$, e non restituisce un singolo stato in modo deterministico ma piuttosto un insieme di stati in modo non-deterministico. 

A livello strutturale, le differenze principali sono queste. Ma **come avviene la computazione in un NFA?** Può sembrare, infatti, un controsenso affermare che l'automa può transitare in un insieme di stati: come si decide in quale di questi stati si transita? La risposta è, in realtà, che si transita in tutti questi stati! Avendo a che fare con NFA, infatti, si parla di più "**rami di computazione**", o anche "**cammini di computazione**", in cui quest'ultima si dirama in corrispondenza di transizioni di stato non-deterministiche. Per capire meglio di cosa stiamo parlando, vediamo uno schema generalizzato che pone a confronto le computazioni di un DFA e di un NFA:

![[confronto_dfa_nfa.png]]

Come si può vedere chiaramente dall'immagine, mentre **un DFA segue un unico flusso di computazione sequenziale**, e deciderà solo al termine dello stesso se accettare o rifiutare l'input ricevuto; **un NFA**, invece, **esegue tutti i suoi cammini di computazione in parallelo**, e ciascuno di questi cammini può terminare con un'accettazione o un rifiuto dell'input ricevuto. In questo contesto, l'accettazione di una sequenza di simboli assume un significato leggermente diverso: infatti, **un NFA accetta "overall" una sequenza se esiste almeno un cammino di computazione accettante**, dunque se almeno uno dei rami generati dalla computazione dell'NFA termina in uno stato accettante.

Come abbiamo detto, un NFA include nel suo alfabeto anche la stringa vuota $\epsilon$; ma cosa vuol dire concretamente ciò nel contesto della computazione? In parole povere, **in corrispondenza di un $\epsilon$-arco, l'NFA si dirama automaticamente nello stato di arrivo di tale arco**, senza bisogno dunque di un ulteriore input. E invece cosa succede se, una volta letto un determinato simbolo, non c'è nessun arco di transizione uscente dallo stato corrente associato a tale simbolo? Semplicemente, **il cammino di computazione considerato "muore"**, viene terminato, e si continuano a considerare gli eventuali altri.  

Ora, abbiamo tutta la conoscenza necessaria per comprendere un **esempio concreto di computazione di un NFA**. Considerando lo stesso automa fornito come esempio all'inizio di questo paragrafo, vediamo cosa succede se gli forniamo la sequenza di input $010110$:

![[computazione_nfa_esempio.png]]

Iniziamo, naturalmente, partendo dallo stato iniziale $q_{1}$, e leggiamo il primo simbolo $0$, che ci porta a rimanere su $q_{1}$; leggiamo poi il secondo simbolo $1$, e troviamo due archi di transizione, dunque la computazione si dirama in due cammini diversi, uno che rimane in $q_{1}$ e un altro che passa a $q_{2}$; al tempo stesso, però, appena arrivati in $q_{2}$ troviamo un arco di transizione con $\epsilon$, dunque viene generato subito anche un terzo cammino, che ci porta nello stato $q_{3}$; ora, leggiamo il terzo simbolo $0$, e notiamo subito che il cammino che si trova in $q_{3}$ muore, dato che $q_{3}$ non presenta nessun arco uscente associato a $0$; e così via. Dallo schema, notiamo che l'NFA finisce per accettare l'input $010110$, dato che almeno uno dei suoi cammini di computazione termina in uno stato accettante (in questo esempio, $q_{4}$). Più in generale, l'automa proposto accetta qualsiasi sequenza di simboli che contiene al suo interno la sotto-sequenza $101$ o $11$.

Come fatto per i DFA, anche per gli NFA possiamo introdurre il concetto di **configurazione**. In questo caso, si tratterà di una tupla $(q,\,x)\in Q\times \Sigma_{\epsilon}^*$, dato che l'alfabeto degli NFA include anche la stringa vuota $\epsilon$. Anche in questo caso, definire la configurazione ci permette di fare passi avanti verso la formalizzazione della computazione: se l'automa $M$ si trova nella configurazione $(q,\,ax)$, e $\delta$ impone che leggere $a$ nello stato $q$ porti l'automa nello stato $p$, allora si sa già che la prossima configurazione di $M$ sarà proprio $(p,\,x)$. Si tratta del medesimo passaggio di **produzione**, ossia:
$$(q,\,ax)\,\vdash_{M}\,(p,\,x)$$
In questo caso, però, la relazione vale se e solo se $p \in \delta(q,\,a)$, e non se i due membri coincidono (questo perché, tecnicamente, negli NFA $\delta(q,\,a)$ è un insieme di stati, non uno stato unico). Come abbiamo fatto in precedenza, anche stavolta è possibile estendere la relazione $\vdash_{M}$ in $\vdash_{M}^*$, e si ha che **la relazione $\vdash_{M}^*$ è riflessiva e transitiva**. Dunque, **la definizione formale di computazione rimane pressoché invariata**.

In generale, **[[ACC_02 - Automi#Trasformare un NFA in un DFA|ogni NFA può essere trasformato in un DFA equivalente]]**, ma costruire un NFA è spesso più semplice.
___
##### Linguaggi regolari tra NFA e DFA

Definiamo i **[[ACC_02 - Automi#Linguaggi|linguaggi regolari]] per gli NFA** nel modo seguente:

> Un linguaggio è detto "**linguaggio regolare per gli NFA**" se esiste un NFA che lo riconosce. Formalmente, indichiamo l'insieme di tali linguaggi con $\mathcal{L}(NFA)$, dove:
> $$\mathcal{L}(NFA)=\{L\subseteq \Sigma^*_{\epsilon}\,|\,\exists\text{ un NFA }N\text{ tale che }L(N)=L\}$$

È possibile dimostrare che l'insieme dei linguaggi regolari per gli NFA coincide con quello dei linguaggi regolari per i DFA, e che tali insiemi coincidano con l'insieme $REG$ definito in precedenza. Vogliamo dimostrare, dunque, che:
$$\mathcal{L}(NFA)=\mathcal{L}(DFA)=REG$$
Per dimostrare tale equivalenza, conviene dividere il procedimento in due parti ben distinte, ossia:
$$\mathcal{L}(NFA)\supseteq\mathcal{L}(DFA)\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\mathcal{L}(NFA)\subseteq\mathcal{L}(DFA)$$
Il primo verso, ossia che **$\mathcal{L}(DFA)$ sia un sottoinsieme di $\mathcal{L}(NFA)$**, è in realtà di banale dimostrazione: sappiamo che, per definizione, gli NFA rappresentano una generalizzazione dei DFA, o meglio che quest'ultimi consistono in un caso particolare di NFA, il che implica che lo stesso vale per i linguaggi riconosciuti da queste due categorie di automi.

Il secondo verso andrà, invece, formalmente dimostrato. L'idea alla base della nostra dimostrazione sarà la seguente: considerando un generico NFA $N=(Q_{N},\,\Sigma,\,\delta_{N},\,q_{0}^N,\,F_{N})$ che riconosca un determinato linguaggio $L$, vogliamo costruire un generico DFA $D=(Q_{D},\,\Sigma,\,\delta_{D},\,q_{0}^D,\,F_{D})$ che riconosca il medesimo linguaggio. Per fare ciò, il DFA $D$ dovrà essere in grado di tenere traccia di tutti i possibili [[ACC_02 - Automi#Definizione di NFA e differenze con i DFA|cammini di computazione]] esplorati dall'NFA $N$. Per semplicità, iniziamo questa costruzione supponendo che non ci siano $\epsilon$-archi (la dimostrazione verrà completata in seguito, aggiungendoli alle supposizioni che stiamo per fare):
- **l'insieme $Q_{D}$ degli stati di $D$**, dato che quest'ultimo dovrà tenere traccia di tutti i possibili cammini di computazione di $N$, **coinciderà con l'insieme $\mathcal{P}(Q_{N})$** (in altre parole, **ogni stato di $D$ corrisponde a un possibile insieme di stati di $N$**);
- l'alfabeto $\Sigma$ rimane identico;
- **la funzione di transizione $\delta_{D}$** è definita come segue: 
$$\delta_{D}:Q_{D}\times \Sigma\to F_{D}\,\,\,\,\,\,\,\,\,\,\delta_{D}(R,\,a)=\bigcup_{r\,\in\,R}\delta_{N}(r,\,a)$$
     Informalmente, la funzione $\delta_{D}$ fa in modo che $D$ passi da uno stato $R$, che in realtà sappiamo rappresentare un insieme di stati $r$ di $N$, a un nuovo stato che rappresenta l'unione degli output dati da $\delta_{N}$ per quello stesso input;
- banalmente, **lo stato iniziale $q_{0}^D$ sarà lo stato corrispondente all'insieme $\{q_{0}^N\}$**;
- **l'insieme $F_{D}$** viene definito come $\{R\in Q_{D}\,|\,R\cap F_{N}\neq \emptyset\}$ (in altre parole, **è l'insieme degli stati $R$ di $D$ tali per cui $R$ contiene almeno uno stato accettante di $N$**).

La correttezza dell'automa $D$ appena creato non verrà dimostrata rigorosamente. A questo punto, per aggiungere la possibilità di $\epsilon$-archi e completare la dimostrazione, andiamo a definire, per ogni stato $R$ di $D$, l'insieme $E(R)$, ossia:
$$E(R)=\{q\in Q_{N}\,|\,q\text{ può essere raggiunto da stati in }R\text{ attraverso 0 o più }\epsilon\text{-archi}\}$$
A questo punto, possiamo utilizzare $E(R)$ per modificare alcune delle caratteristiche del DFA $D$: innanzitutto, visto che è possibile che $N$ abbia degli $\epsilon$-archi uscenti dal suo stato iniziale $q_{0}^N$, definiamo il nuovo stato iniziale $q_{0}^D$ come:
$$q_{0}^D=E(\{q_{0}^N\})$$
Modifichiamo anche la funzione di transizione $\delta_{D}$:
$$\delta_{D}(R,\,a)=\bigcup_{r\,\in\,R}E(\delta_{N}(r,\,a))$$
Abbiamo completato, a questo punto, la costruzione dell'automa $D$, dimostrando il teorema iniziale.
___
##### Trasformare un NFA in un DFA

Nella [[ACC_02 - Automi#Linguaggi regolari tra NFA e DFA|dimostrazione]] che abbiamo visto nel paragrafo precedente, abbiamo visto come creare, generalmente, un DFA equivalente a un NFA. Vediamo come farlo in modo concreto, partendo da un NFA $N$ e trasformandolo in un DFA $D$.

Consideriamo, ad esempio, il seguente NFA $N$:

![[nfa_to_dfa_esempio.png]]

L'**insieme degli stati** di $N$ è $Q_{N}=\{1,\,2,\,3\}$, dunque sappiamo subito che il DFA $D$ avrà un insieme di stati:$$Q_{D}=\mathcal{P}(Q_{N})=\{\emptyset,\,\{1\},\,\{2\},\,\{3\},\,\{1,\,2\},\,\{2,\,3\},\,\{1,\,3\},\,\{1,\,2,\,3\}\}$$Gli **stati iniziali** di $D$ saranno dati dall'insieme $E(\{1\})$, ossia dall'insieme degli stati raggiungibili da $1$ passando attraverso $\epsilon$-archi (più $1$ stesso); abbiamo un solo $\epsilon$-arco uscente da $1$, che porta a $3$, quindi otteniamo:$$q_{0}^D=E(\{1\})=\{1,\,3\}$$Per quanto riguarda gli **stati accettanti** di $D$, ossia l'insieme $F_{D}$, esso conterrà tutti gli stati che, al loro interno, contengono lo stato accettante di $N$. Dunque:
$$F_{D}=\{\{1\},\,\{1,\,2\},\,\{1,\,3\},\,\{1,\,2,\,3\}\}$$
Infine, determiniamo la **funzione di transizione** $\delta_{D}$, analizzando il comportamento dell'automa $D$ in base ai possibili input ricevuti e allo stato in cui esso viene ricevuto. Analizziamo, per primo, lo stato $\{2\}$:
- se viene letto $a$, $D$ va nello stato $\{2,\,3\}$ (in $N$, lo stato $2$ va sia in sé stesso che in $3$ con tale input, e non si va più lontano tramite $\epsilon$-archi); 
- se viene letto $b$, $D$ va nello stato $\{3\}$ (in $N$, lo stato $2$ va solo nello stato $3$ con tale input, e non si va più lontano tramite $\epsilon$-archi). 

Vediamo, poi, come ci si comporta nello stato $\{1\}$:
- se viene letto $a$, $D$ va nello stato $\emptyset$ (in $N$, non c'è un arco di transizione associato ad $a$ uscente dallo stato $1$);
- se viene letto $b$, $D$ va nello stato $\{2\}$ (in $N$, lo stato $1$ va solo nello stato $2$ con tale input, e non si va più lontano tramite $\epsilon$-archi).

Passiamo allo stato $\{3\}$:
- se viene letto $a$, $D$ va nello stato $\{1,\,3\}$ (in $N$, lo stato $3$ va solo nello stato $1$ con tale input, ma torna anche in $3$ tramite un $\epsilon$-arco);
- se viene letto $b$, $D$ va nello stato $\emptyset$ (in $N$, non c'è un arco di transizione associato a $b$ uscente dallo stato $3$).

Ora vediamo come ci si comporta con stati un po' più particolari, come ad esempio $\{1,\,2\}$:
- se viene letto $a$, $D$ va nello stato $\{2,\,3\}$ (in $N$, non c'è un arco di transizione associato ad $a$ uscente dallo stato $1$; al tempo stesso, però, lo stato $2$ va sia in sé stesso che in $3$ con tale input);
- se viene letto $b$, $D$ va nello stato $\{2,\,3\}$ (in $N$, lo stato $1$ va solo nello stato $2$ con tale input; al tempo stesso, lo stato $2$ va solo nello stato $3$ con tale input).

Procedendo in modo analogo per gli stati rimanenti, abbiamo a questo punto tutte le caratteristiche necessarie per disegnare il diagramma dell'automa $D$:

![[nfa_to_dfa_esempio1.png]]

L'automa ottenuto può essere semplificato osservando che nessun arco di transizione entra negli stati $\{1\}$ e $\{1,\,2\}$, per cui essi potranno essere rimossi senza ripercussioni. Facendo ciò, l'automa $D$ diventa:

![[nfa_to_dfa_esempio2.png]]
___
## Operazioni regolari (continua)

[[ACC_02 - Automi#Esempi di operazioni regolari e dimostrazione della chiusura rispetto all'unione|In precedenza]], ci eravamo fermati nel dimostrare la chiusura dei linguaggi regolari rispetto alle operazioni considerate per l'eccessiva complessità delle prove utilizzando automi deterministici. Tuttavia, ora che è stato introdotto il [[ACC_02 - Automi#Non-determinismo|non-determinismo]] e l'NFA, tali dimostrazioni potranno essere esposte molto più semplicemente.

##### Chiusura rispetto all'unione tramite NFA

Come prima cosa, torniamo a dimostrare la **chiusura rispetto all'operazione di unione**, ma stavolta facciamolo **tramite NFA** piuttosto che tramite DFA.

Ricordiamo lo scopo della dimostrazione dal punto di vista formale. Si vuole dimostrare che, avendo due linguaggi regolari $A_{1}$ e $A_{2}$, anche l'unione $A_{1}\cup A_{2}$ è regolare. Per questa nuova dimostrazione, l'idea alla base sarà pressoché la medesima della prima: poiché $A_{1}$ e $A_{2}$ sono entrambi regolari, sappiamo che esiste un NFA $N_{1}$ che riconosce $A_{1}$, e un altro NFA $N_{2}$ che riconosce $A_{2}$, dunque vogliamo costruire, a partire da $N_{1}$ e $N_{2}$, un terzo NFA $N$ che riconosca l'unione $A_{1}\cup A_{2}$; in altre parole, l'automa $N$ dovrà accettare qualsiasi input che verrebbe accettato da $N_{1}$ o da $N_{2}$. Fare ciò lavorando con NFA sarà molto più semplice e intuitivo rispetto ai DFA: $N$, infatti, avrà semplicemente come stato iniziale un nuovo stato che si dirama subito negli stati iniziali di $N_{1}$ ed $N_{2}$ tramite $\epsilon$-archi, e questi ultimi verranno conservati invariati all'interno di $N$. Per capire meglio cosa stiamo dicendo, si consideri la seguente rappresentazione grafica:

![[chiusura_unione_nfa.png]]

In questo modo, sfruttando il non-determinismo, sarà possibile eseguire sia $N_{1}$ che $N_{2}$ simultaneamente. Vediamo di formalizzare quanto detto finora. Partendo da $N_{1}=(Q_{1},\,\Sigma,\,\delta_{1},\,q_{1},\,F_{1})$ che riconosce il linguaggio $A_{1}$, e da $N_{2}=(Q_{2},\,\Sigma,\,\delta_{2},\,q_{2},\,F_{2})$ che riconosce il linguaggio $A_{2}$, costruiamo il nuovo NFA $N=(Q,\,\Sigma,\,\delta,\,q_{0},\,F)$ che riconosca il linguaggio $A_{1}\cup A_{2}$, tale per cui:
- $Q=\{q_{0}\}\cup Q_{1}\cup Q_{2}$, dunque gli stati di $N$ sono tutti gli stati di $N_{1}$ e $N_{2}$, con l'aggiunta di un nuovo stato iniziale $q_{0}$;
- la funzione di transizione $\delta$ è definita nel modo seguente:
$$\delta(q,\,a)=\begin{cases} \delta_{1}(q,\,a) & \text{se }q\in Q_{1} \\ \delta_{2}(q,\,a) & \text{se }q\in Q_{2} \\ \{q_{1},\,q_{2}\} & \text{se }q=q_{0}\text{ e }a=\epsilon \\ \emptyset & \text{se }q=q_{0}\text{ e }a\neq \epsilon \end{cases}$$
- $q_{0}$ è, come appena detto, lo stato iniziale di $N$;
- $F=F_{1}\cup F_{2}$, dunque gli stati accettanti di $N$ sono tutti gli stati accettanti di $N_{1}$ e $N_{2}$, in modo che $N$ accetti se accetta almeno uno tra $N_{1}$ e $N_{2}$.
___
##### Chiusura rispetto alla concatenazione tramite NFA

Passiamo, ora, al dimostrare la **chiusura rispetto all'operazione di concatenazione**, e per farlo affidiamoci sempre agli **NFA**. Vogliamo, dunque, dimostrare che avendo due linguaggi regolari $A_{1}$ e $A_{2}$, anche il linguaggio $A_{1} \circ A_{2}$ è regolare.

L'idea di base è analoga agli approcci utilizzati finora: poiché $A_{1}$ e $A_{2}$ sono entrambi regolari, sappiamo che esiste un NFA $N_{1}$ che riconosce $A_{1}$, e un altro NFA $N_{2}$ che riconosce $A_{2}$, dunque vogliamo costruire, a partire da $N_{1}$ e $N_{2}$, un terzo NFA $N$ che riconosca la concatenazione $A_{1}\circ A_{2}$; in altre parole, l'automa $N$ dovrà accettare qualsiasi input divisibile in due sezioni tali per cui la prima sia accettata da $N_{1}$ e la seconda da $N_{2}$. Per fare ciò, **poniamo come stato iniziale di $N$ lo stato iniziale di $N_{1}$**, dato che la computazione dovrà partire proprio da lui; poi, **a partire dagli stati accettanti di $N_{1}$ usciranno degli $\epsilon$-archi diretti nello stato iniziale di $N_{2}$**, in modo che la computazione si possa diramare in $N_{2}$ ogni volta che $N_{1}$ si trova in uno stato accettante (ciò implica che si è trovata una prima sezione di input accettata da $N_{1}$, dunque si potrà computare sulla seconda sezione, che sarà competenza di $N_{2}$); infine, **gli stati accettanti di $N$ saranno gli stati accettanti di $N_{2}$**, dunque $N$ accetterà la sequenza in input solamente se anche $N_{2}$ finirà per accettare la sua sezione della stessa. Per capire meglio cosa stiamo dicendo, si consideri la seguente rappresentazione grafica:

![[chiusura_concatenazione_nfa.png]]

Vediamo di formalizzare quanto detto finora. Partendo da $N_{1}=(Q_{1},\,\Sigma,\,\delta_{1},\,q_{1},\,F_{1})$ che riconosce il linguaggio $A_{1}$, e da $N_{2}=(Q_{2},\,\Sigma,\,\delta_{2},\,q_{2},\,F_{2})$ che riconosce il linguaggio $A_{2}$, costruiamo il nuovo NFA $N=(Q,\,\Sigma,\,\delta,\,q_{1},\,F_{2})$ che riconosca il linguaggio $A_{1}\circ A_{2}$, tale per cui:
- $Q=Q_{1}\cup Q_{2}$, dunque gli stati di $N$ sono tutti gli stati di $N_{1}$ e $N_{2}$;
- la funzione di transizione $\delta$ è definita nel modo seguente:
$$\delta(q,\,a)=\begin{cases} \delta_{1}(q,\,a) & \text{se }q\in Q_{1}\text{ e }q\not\in F_{1} \\ \delta_{1}(q,\,a) & \text{se }q\in F_{1} \text{ e }a\neq \epsilon \\ \delta_{1}(q,\,a)\cup\{q_{2}\} & \text{se }q\in F_{1}\text{ e }a=\epsilon \\ \delta_{2}(q,\,a) & \text{se }q\in Q_{2} \end{cases}$$
- $q_{1}$ coincide con lo stato iniziale di $N_{1}$;
- $F_{2}$ coincide con l'insieme degli stati accettanti di $F_{2}$.
___
##### Chiusura rispetto alla star tramite NFA

Terminiamo il capitolo sulle operazioni regolari dimostrando la **chiusura rispetto all'operazione star**, nuovamente tramite NFA. Vogliamo, dunque, dimostrare che avendo un linguaggio regolare $A_{1}$, anche il linguaggio $A_{1}^*$ è regolare.

Poiché $A_{1}$ è regolare, sappiamo che esiste un NFA $N_{1}$ che riconosce $A_{1}$, dunque vogliamo costruire a partire da esso un nuovo NFA $N$ che riconosca che riconosca la star $A_{1}^*$; in altre parole, l'automa $N$ dovrà accettare qualsiasi input divisibile in un certo numero di sezioni tali per cui ognuna di esse venga accettata da $N_{1}$. Per fare ciò, basterà **modificare $N_{1}$ aggiungendo $\epsilon$-archi uscenti dai suoi stati accettanti e diretti nel suo stato iniziale**: in questo modo, una volta che la computazione giunge al termine di una sezione di input accettata da $N_{1}$, $N$ ricomincerà da capo e verificherà che lo stesso accada per la successiva sezione. Un ulteriore accorgimento da fare è **aggiungere a $N$ un nuovo stato iniziale che sia anche uno stato accettante, da cui parte un $\epsilon$-arco diretto nello stato iniziale di $N_{1}$**: in questo modo, si permette a $N$ di accettare la stringa vuota $\epsilon$, input che fa sempre parte di un linguaggio generato da un'operazione star. Per capire meglio cosa stiamo dicendo, si consideri la seguente rappresentazione grafica:

![[chiusura_star_nfa.png]]

Vediamo di formalizzare quanto detto finora. Partendo da $N_{1}=(Q_{1},\,\Sigma,\,\delta_{1},\,q_{1},\,F_{1})$ che riconosce il linguaggio $A_{1}$, costruiamo il nuovo NFA $N=(Q,\,\Sigma,\,\delta,\,q_{0},\,F)$ che riconosca il linguaggio $A_{1}^*$, tale per cui:
- $Q=\{q_{0}\}\cup Q_{1}$, dunque gli stati di $N$ sono tutti gli stati di $N_{1}$, con l'aggiunta di un nuovo stato iniziale $q_{0}$;
- la funzione di transizione $\delta$ è definita nel modo seguente:
$$\delta(q,\,a)=\begin{cases} \delta_{1}(q,\,a) & \text{se }q\in Q_{1}\text{ e }q\not\in F_{1} \\ \delta_{1}(q,\,a) & \text{se }q\in F_{1}\text{ e }a\neq \epsilon \\ \delta_{1}(q,\,a)\cup\{q_{1}\} & \text{se }q\in F_{1}\text{ e }a=\epsilon \\ \{q_{1}\} & \text{se }q=q_{0}\text{ e }a=\epsilon \\ \emptyset & \text{se }q=q_{0}\text{ e }a\neq \epsilon \end{cases}$$
- $q_{0}$ è, come appena detto, lo stato iniziale di $N$;
- $F=\{q_{0}\}\cup F_{1}$, dunque gli stati accettanti di $N$ sono tutti gli stati accettanti di $N_{1}$, con l'aggiunta di $q_{0}$.
___
## Espressioni regolari

Così come in aritmetica, utilizzando numeri e operazioni, è possibile costruire varie espressioni, allo stesso modo nella teoria della computazione è possibile, utilizzando **simboli e [[ACC_02 - Automi#Operazioni regolari|operazioni regolari]]**, costruire varie "**espressioni regolari**". Possiamo vedere le espressioni regolari come una sorta di **generalizzazione compressa di un determinato linguaggio**: sostanzialmente, il valore di un espressione regolare coincide con un determinato linguaggio, dunque con un determinato insieme di possibili stringhe di simboli generate proprio a partire da tale espressione regolare. Per comprendere meglio quanto appena detto, vediamo un primo esempio con la seguente espressione regolare:
$$(0\cup 1)0^*$$
Il valore di questa espressione regolare è il linguaggio che consiste di tutte le stringhe che iniziano con uno $0$ o con un $1$, e che proseguono con un qualsiasi numero di $0$. È possibile ottenere questo risultato semplicemente **scomponendo l'espressione regolare nelle sue parti**: i simboli $0$ e $1$ possono essere visti come gli insiemi $\{0\}$ e $\{1\}$, dunque la notazione $(0\cup 1)$ denota l'insieme $\{0\}\cup \{1\}=\{0,\,1\}$; successivamente, $0^*$ può essere visto come l'insieme $\{0\}^*$, dunque come l'insieme di tutte le stringhe contenenti solamente un numero qualsiasi di $0$; per completare il quadro, è sottinteso tra le due parti appena analizzate il simbolo della concatenazione ($\circ$), che connette le due stringhe per ottenere il valore dell'intera espressione regolare.

Un altro esempio può essere l'espressione regolare:
$$(0\cup 1)^*$$
[TODO: Esempio (LIBRO: pag. 46)]

Così come in aritmetica, anche nelle espressioni regolari c'è un **ordine di precedenza tra le operazioni**: a meno di parentesi che impongano il contrario, le operazioni regolari dovranno essere eseguite nel seguente ordine:
1. **star**;
2. **concatenazione**;
3. **unione**.

##### Definizione formale di espressione regolare

> Diciamo che $R$ è un'**espressione regolare** sull'alfabeto $\Sigma$ (appartenente, dunque, all'insieme $re(\Sigma)$) se $R$ consiste in una delle seguenti:
> 1. $a$, per qualche simbolo $a\in \Sigma$;
> 2. $\epsilon$;
> 3. $\emptyset$;
> 4. $(R_{1}\cup R_{2})$, con $R_{1},\,R_{2}\in re(\Sigma)$;
> 5. $(R_{1}\circ R_{2})$, con $R_{1},\,R_{2}\in re(\Sigma)$;
> 6. $(R_{1})^*$, con $R_{1}\in re(\Sigma)$.

In altre parole, i punti $1$ e $2$ rappresentano, rispettivamente, i linguaggi $\{a\}$ e $\{\epsilon\}$; il punto $3$ rappresenta il linguaggio vuoto, dunque non contenente alcuna stringa; i punti $4$, $5$ e $6$ rappresentano i linguaggi ottenuti prendendo l'unione o la concatenazione dei linguaggi $R_{1}$ ed $R_{2}$, o lo star del linguaggio $R_{1}$. La definizione appena fornita è una "**definizione induttiva**", dato che $R_{1}$ e $R_{2}$ sono sempre espressioni più piccole di $R$. Per comodità, da ora in poi indicheremo con $R^+$ il linguaggio generato dall'espressione $RR^*$: mentre $R^*$ contiene tutte le stringhe che sono concatenazione di 0 o più stringhe di $R$, il linguaggio $R^+$ contiene dunque tutte le stringhe che sono concatenazione di almeno una stringa di $R$; possiamo, dunque, affermare che $R^+\cup \epsilon=R^*$. Denotiamo, poi, con $R^k$ la concatenazione di $k$ stringhe di $R$.

Per distinguere tra un'espressione regolare $R$ e il linguaggio che descrive, indichiamo con **$L(R)$** il **linguaggio associato ad $R$**.

Vediamo una serie di ulteriori esempi di espressioni regolari associate ai linguaggi che generano, in modo da capire meglio come funziona tale passaggio (assumiamo di avere un alfabeto $\Sigma=\{0,\,1\}$):
$$\begin{align} & 0^*10^* = \{w\,|\,w \text{ contiene un solo }1\} \\ & \Sigma^*1\Sigma^* = \{w\,|\,w\text{ contiene almeno un }1\} \\ & \Sigma^*001\Sigma^* = \{w\,|\,w\text{ contiene al suo interno la sotto-stringa }001\} \\ & 1^*(01^+)^* = \{w\,|\,\text{ogni }0\text{ contenuto in }w\text{ è seguito da almeno un }1\} \\ & (\Sigma \Sigma)^*=\{w\,|\,w\text{ è una stringa di lunghezza pari}\} \\ & (\Sigma \Sigma \Sigma)^* = \{w\,|\,\text{la lunghezza di }w\text{ è un multiplo di }3\} \\ & 01\cup 10 = \{01,\,10\} \\ & 0\Sigma^*0\cup 1 \Sigma^*1\cup 0 \cup 1 = \{w\,|\,w\text{ inizia e termina con lo stesso simbolo}\} \\ & (0\cup \epsilon)1^* = 01^*\cup 1^* \\ & (0\cup \epsilon)(1\cup \epsilon) = \{\epsilon,\,0,\,1,\,01\} \\ & 1^*\emptyset = \emptyset \\ & \emptyset^* = \{\epsilon\} \end{align}$$

Considerando una qualsiasi espressione regolare $R$, valgono le seguenti identità:
- $R\cup \emptyset = R$, ossia **aggiungere il linguaggio vuoto a un qualsiasi altro linguaggio non modifica quest'ultimo**;
- $R\circ \epsilon = R$, ossia **concatenare la stringa vuota a una qualsiasi altra stringa non modifica quest'ultima**;
- **$R\cup \epsilon$ può non essere uguale a $R$**;
- **$R\circ \emptyset$ può non essere uguale a $R$**.
___
##### Equivalenza tra espressioni regolari e automi finiti

Come abbiamo anticipato più volte, **ogni espressione regolare descrive un determinato linguaggio**. È possibile, a tal fine, dimostrare che **ogni espressione regolare può essere trasformata in un [[ACC_02 - Automi#Automi finiti|automa finito]] che riconosce il linguaggio descritto dalla stessa**, e viceversa; in altre parole, queste due parti risultano essere sostanzialmente equivalenti nella loro potenza descrittiva, ed è dimostrabile perciò il seguente teorema:

> **Un linguaggio è regolare se e solo se esiste un'espressione regolare che lo descrive.**

Tale teorema deriva proprio da quanto appena detto: essendo un linguaggio definibile "regolare" se e solo se esiste un automa che lo accetta, ed essendo un automa equivalente a una determinata espressione regolare, per fare in modo che un linguaggio possa essere regolare dovrà esistere un'espressione regolare che lo descrive. 

**Scomponiamo il teorema principale**, basato su una doppia implicazione, **nelle due implicazioni che lo definiscono**, e dimostriamo ciascuna di esse singolarmente, partendo dalla seguente:

> Se un linguaggio è descritto da un'espressione regolare, allora esso è regolare.

Per dimostrare quest'affermazione, l'idea alla base è quella di **trasformare un'espressione regolare generica $R$**, che descriva un linguaggio $L(R)=A$, **in un [[ACC_02 - Automi#Non-determinismo|NFA]] $N$** che riconosca $A$, o in altre parole tale per cui $L(N)=L(R)=A$. Per conseguire tale obiettivo, scomponiamolo nelle 6 casistiche distinte dalla [[ACC_02 - Automi#Definizione formale di espressione regolare|definizione di espressione regolare]] fornita poco fa:
-  nel caso in cui $R=a$ per qualche $a\in \Sigma$, si avrà che $L(R)=\{a\}$, e un NFA $N$ che riconosca tale linguaggio può essere semplicemente il seguente:
      
      ![[dim_equivalenza_regexautomi_1.png]]

- nel caso in cui $R=\epsilon$, si avrà che $L(R)=\{\epsilon\}$, e un NFA $N$ che riconosca tale linguaggio può essere semplicemente il seguente:

     ![[dim_equivalenza_regexautomi_2.png]]

- nel caso in cui $R=\emptyset$, si avrò che $L(R)=\emptyset$, e un NFA $N$ che riconosca tale linguaggio può essere semplicemente il seguente:

     ![[dim_equivalenza_regexautomi_3.png]]

- per gli altri tre casi, dunque rispettivamente quelli in cui $R=R_{1}\cup R_{2}$, $R=R_{1}\circ R_{2}$ e $R = R_{1}^*$, si potranno utilizzare le costruzioni date nelle dimostrazioni relative alla [[ACC_02 - Automi#Operazioni regolari (continua)|chiusura dei linguaggi regolari rispetto alle operazioni regolari]], nel senso che si potrà costruire l'NFA $N$ equivalente a $R$ a partire dagli NFA $N_{1}$ e $N_{2}$ relativi, rispettivamente, a $R_{1}$ e $R_{2}$.

Avendo dimostrato che esiste un automa che riconosca il linguaggio descritto da un'espressione regolare in tutti i casi possibili di quest'ultima, l'ipotesi è così dimostrata. 

[TODO: Esempi di trasformazione di espressioni regolari in NFA (LIBRO: pag. 48 - 49)]

Manca ora da dimostrare la seconda implicazione che compone il teorema iniziale, ossia:

> Se un linguaggio è regolare, allora è descritto da un'espressione regolare.

Stavolta, l'idea alla base di questa dimostrazione sarà la seguente: sapendo che il linguaggio $A$ è regolare, sappiamo perciò che esiste un automa che lo accetta; il nostro obiettivo sarà, dunque, trasformare tale automa in un'espressione regolare. Per fare ciò, passeremo per un nuovo tipo di automa: il **GNFA**, o "**Generalized Non-Deterministic Finite Automaton**", che consiste semplicemente in **un NFA nel quale gli archi di transizione possono avere anche espressioni regolari come etichette**, invece che solamente simboli dell'alfabeto $\Sigma$ e la stringa vuota $\epsilon$. Dunque, dal punto di vista della computazione, la principale differenza tra un GNFA e un normale NFA è che **il GNFA legge i simboli in input a blocchi**, e non necessariamente uno alla volta, e percorre un arco di transizione se legge un blocco di simboli che formano una stringa descritta dall'espressione regolare associata a tale arco. Ricordiamo, poi, che ovviamente il GNFA è non deterministico, dunque per sua natura **potrà avere diversi modi di elaborare la medesima stringa di simboli in input**. Infine, come per gli altri automi visti finora, un GNFA accetta il suo input se la sua computazione può far sì che esso si trovi in uno stato accettante al termine della sequenza di simboli in input. Un esempio di GNFA può essere il seguente:

![[gnfa_esempio.png]]

Per comodità, nella nostra trattazione, utilizzeremo GNFA che abbiano sempre le seguenti caratteristiche:
- **lo stato iniziale ha archi di transizione uscenti verso tutti gli altri stati**, ma **nessun arco di transizione entrante**;
- **esiste un solo stato accettante**, ed esso presenta **solo archi di transizione entranti** ma nessun arco di transizione uscente;
- **lo stato iniziale non può coincidere con lo stato accettante**;
- eccetto per lo stato iniziale e lo stato accettante, **è presente uno e un solo arco di transizione per ogni coppia ordinata di stati possibile**, e anche **archi di transizione che vanno da ogni stato in sé stesso** (per semplicità, d'ora in poi chiameremo tali archi "**autoanelli**").

Formalizzando quanto detto finora:

>  Un **automa finito non-deterministico generalizzato**, o "**GNFA**" (Generalized Non-Deterministic Finite Automaton), è una tupla $(Q,\,\Sigma,\,\delta,\,q_{start},\,q_{accept})$, dove:
> - **$Q$** è un insieme finito chiamato "**insieme degli stati**";
> - **$\Sigma$** è un insieme finito chiamato "**alfabeto**";
> - **$\delta:(Q\,/\,\{q_{accept}\})\times(Q\,/\,\{q_{start}\})\to \mathcal{R}$** è una "**funzione di transizione**";
> - **$q_{start}\in Q$** è lo **stato iniziale**;
> - **$q_{accept}\in Q$** è lo **stato accettante**.

Approfondiamo meglio la definizione di **funzione di transizione per i GNFA**, che rappresenta la maggiore differenza rispetto alle definizioni degli altri automi visti finora. Essa ha la seguente firma:
$$\delta:(Q \, / \, \{q_{accept}\})\times (Q\, /\, \{q_{start}\})\to \mathcal{R}$$
Il simbolo $\mathcal{R}$ rappresenta l'insieme di tutte le espressioni regolari generabili a partire dall'alfabeto $\Sigma$ (insieme denotato finora con $re(\Sigma)$), mentre $q_{accept}$ e $q_{start}$, come abbiamo appena visto, rappresentano rispettivamente lo stato accettante e lo stato iniziale del GNFA. Dunque, se $\delta(q_{i},\,q_{j})=R$, vorrà dire che l'arco di transizione che va dallo stato $q_{i}$ allo stato $q_{j}$ avrà come etichetta l'espressione regolare $R$. Si noti dunque come, a differenza delle funzioni di transizione utilizzate per [[ACC_02 - Automi#Automi finiti|DFA]] ed NFA, **la funzione $\delta$ nei GNFA è più un sistema di etichettatura dell'automa** e non una "regola di movimento": piuttosto che determinare la destinazione della transizione in base a stato di partenza e input, stavolta $\delta$ ci permette di **identificare le espressioni regolari che regolano tali transizioni, avendo noti gli stati da collegare** (ciò è, del resto, coerente con la definizione di funzione, dato che come detto in precedenza vi è uno e un solo arco di transizione per ogni coppia ordinata di stati possibile).

Ora, avendo ben chiaro il funzionamento dei GNFA, siamo pronti a procedere nella nostra dimostrazione, partendo con il **trasformare un DFA in un GNFA**. L'obiettivo dei prossimi passaggi sarà dunque **trasformare il DFA in una struttura più rigida e uniforme** (il GNFA, appunto), e al tempo stesso **mantenere inalterato il linguaggio riconosciuto dal DFA di partenza**. Tali passaggi sono:
1. **aggiungere un nuovo stato iniziale, con un $\epsilon$-arco uscente verso il vecchio stato iniziale**, in modo che venga rispettato il vincolo che impone che lo stato iniziale non possa avere archi di transizione entranti;
2. **aggiungere un nuovo stato accettante, con $\epsilon$-archi entranti dai vecchi stati accettanti**, in modo che venga rispettato il vincolo che impone che ci sia un solo stato accettante, e che quest'ultimo non abbia archi di transizione uscenti;
3. **sostituire etichette multiple o archi di transizione multipli tra la stessa coppia di stati con l'unione tra di essi** (in altre parole, se un arco tra due stati ha più etichette, o se ci sono più archi che collegano gli stessi due stati nella stessa direzione, si dovrà sostituire il tutto con un solo arco la cui etichetta sarà l'unione delle etichette), in modo che venga rispettato il vincolo che impone che a ogni coppia ordinata di stati corrisponda uno e un solo arco di transizione;
4. **aggiungere archi con etichetta $\emptyset$ tra gli stati non collegati**, in modo che venga rispettato il vincolo che impone che siano presenti archi di transizione tra ogni coppia ordinata di stati possibile, inclusi gli autoanelli (ciò non altererà il linguaggio riconosciuto dall'automa, dato che un arco etichettato con $\emptyset$ non potrà mai essere attraversato).

Ora che siamo arrivati a trasformare un DFA in un GNFA, il prossimo passo sarà **trasformare un GNFA in un'espressione regolare**. L'idea di base è la seguente: supponiamo che un GNFA abbia $k$ stati; poiché un GNFA deve necessariamente avere uno stato iniziale e uno stato accettante, e quest'ultimi non possono coincidere, sappiamo per certo che $k\ge 2$; dunque, se $k>2$, il nostro obiettivo sarà semplificarlo e trasformarlo in un GNFA con $k-1$ stati, mentre se $k=2$ il GNFA sarà costituito solamente da un arco di transizione che collega lo stato iniziale allo stato accettante, e l'etichetta di tale arco sarà proprio l'espressione regolare equivalente al GNFA. Per capire meglio il ragionamento appena esposto, di seguito schematizziamo un esempio di applicazione dello stesso su un DFA con 3 stati:

![[trasformazione_dfa_regex_esempio.png]]

Il passo cruciale è proprio la **costruzione di un GNFA equivalente a quello di partenza, ma con uno stato in meno**. Ciò che dovremo fare sarà, sostanzialmente, **estrarre uno stato dall'automa** e **modificare quest'ultimo in modo che sia ancora riconosciuto lo stesso linguaggio**; per questa operazione **può essere scelto qualsiasi stato, purché non sia lo stato iniziale o quello accettante**. La modifica che andremo a fare può essere vista molto semplicemente: in parole povere, chiamando $q_{rip}$ lo stato che andiamo a rimuovere, quello che dovremo fare sarà **modificare le etichette degli archi di transizione restanti**, in modo che essi reintegrino le computazioni perse e, dati due stati $q_{i}$ e $q_{j}$, descrivano tutte le stringhe di input che porterebbero l'automa da $q_{i}$ a $q_{j}$, o direttamente o tramite $q_{rip}$. Così facendo, ci assicuriamo che il nuovo GNFA ottenuto riconosca il medesimo linguaggio del GNFA di partenza.

Formalizziamo quanto detto. In generale, un GNFA accetta una stringa di simboli $w\in \Sigma^*$ se $w=w_{1}w_{2}\dots w_{k}$, dove ogni $w_{i}$ è contenuto in $\Sigma^*$, ed esiste una sequenza di stati $q_{0}q_{1}\dots q_{k}$ tale per cui:
- $q_{0}=q_{start}$;
- $q_{k}=q_{accept}$;
- per ogni $i$, si ha che $w_{i}\in L(R_{i})$, con $R_{i}=\delta(q_{i\,-\,1},\,q_{i})$ (in altre parole, $R_{i}$ deve essere l'espressione regolare associata all'arco che va da $q_{i\,-\,1}$ a $q_{i}$).

Dato un DFA $M$, che riconosce un linguaggio $A$, trasformiamo prima di tutto $M$ in un GNFA $G$, tramite i 4 passaggi visti in precedenza. In seguito, andiamo a trasformare $G$ nell'espressione regolare equivalente tramite la **$CONVERT(G)$**. Definiamo formalmente $CONVERT(G)$ come una **procedura ricorsiva**, in cui il **caso base** è rappresentato dal caso in cui **$G$ ha un numero di stati $k=2$**. Di seguito, vengono esposti formalmente i passaggi di tale procedura:
1. se $k=2$, allora $G$ consisterà di uno stato iniziale, uno stato accettante e un singolo arco di transizione che collega quest'ultimi, dunque si restituisce l'espressione regolare $R$ associata a tale arco;
2. se $k>2$, scegliere un qualsiasi stato $q_{rip}\in Q$ diverso da $q_{start}$ e da $q_{accept}$, e sia $G'=(Q',\,\Sigma,\,\delta',\,q_{start},\,q_{accept})$, dove $Q'=Q\, /\, \{q_{rip}\}$ e, per ogni $q_{i}\in Q'\, / \, \{q_{accept}\}$ e $q_{j}\in Q'\, /\, \{q_{start}\}$, si ha che $\delta'(q_{i},\,q_{j})=(R_{1})(R_{2})^*(R_{3})\cup R_{4}$, dove $R_{1}=\delta(q_{i},\,q_{rip})$, $R_{2}=\delta(q_{rip},\,q_{rip})$, $R_{3}=\delta(q_{rip},\,q_{j})$ e $R_{4}=\delta(q_{i},\,q_{j})$;
3. riapplicare la procedura su $G'$, calcolando dunque $CONVERT(G')$.

Per completare la nostra dimostrazione, dimostriamo anche la correttezza della procedura $CONVERT$, e dunque il fatto che **per ogni GNFA $G$, $CONVERT(G)$ è equivalente a $G$**. Dimostriamola per **induzione** su $k$, ossia il numero di stati di tale GNFA. Partiamo dal **caso base**, ossia il caso in cui $k=2$: se $G$ ha solo 2 stati, come abbiamo detto più volte, esso potrà avere un solo arco di transizione, dunque l'espressione regolare associata a tale arco descriverà tutte le stringhe che permettono a $G$ di raggiungere il suo stato accettante, motivo per cui essa sarà a tutti gli effetti equivalente a $G$. Procediamo quindi con il **passo induttivo**: assumendo che l'ipotesi sia vera per GNFA con $k-1$ stati, proviamo a dimostrare che ciò valga anche per GNFA con $k$ stati. Prima di tutto, mostriamo che $G$ e $G'$ riconoscono lo stesso linguaggio, e per fare ciò procediamo in due direzioni:
$$\text{se }G\text{ accetta un input }w\text{, allora lo accetta anche }G'\,\,\,\,\,\,\,\,\,\,\text{se }G'\text{ accetta un input }w\text{, allora lo accetta anche }G$$
Supponiamo che $G$ accetti un input $w$: ciò implica che, in un ramo accettante della sua computazione, $G$ entri in una sequenza di stati
$$q_{start}q_{1}q_{2}q_{3}\dots q_{accept}$$
Riconosciamo, a questo punto, due possibili scenari:
- se $q_{rip}$ non è contenuto in tale sequenza, tutti gli stati percorsi dalla computazione esistono ancora in $G'$, e la stessa sequenza di stati rimane valida dato che $R_{4}$ (i vecchi modi per arrivare da $q_{i}$ a $q_{j}$ in modo diretto) viene conservato nella nuova etichetta come parte di un'unione;
- se $q_{rip}$ è contenuto in tale sequenza, sarà possibile eliminare qualsiasi successione di uno o più $q_{rip}$ consecutivi ottenendo comunque una computazione accettante anche per $G'$, dato che la sotto-stringa di input relativa a tale successione viene catturata dalla nuova etichetta (il passaggio dallo stato precedente alla prima occorrenza di $q_{rip}$ corrisponde a $R_{1}$, eventuali autoanelli su $q_{rip}$ corrispondono a $R_{2}^*$, il passaggio dall'ultima occorrenza di $q_{rip}$ allo stato successivo corrisponde a $R_{3}$).

Possiamo quindi ritenere dimostrata la prima affermazione, dunque se $G$ accetta un input $w$, allora tale input verrà accettato anche da $G'$. Ma è vero anche il contrario? Supponiamo che $G'$ accetti un input $w$: poiché ogni arco tra due stati $q_{i}$ e $q_{j}$ in $G'$ descrive la collezione delle stringhe di simboli che portano da $q_{i}$ a $q_{j}$ in $G$, o direttamente o indirettamente attraverso $q_{rip}$, banalmente è certo che anche $G$ debba accettare lo stesso input. Abbiamo, dunque, dimostrato che $G$ e $G'$ riconoscono lo stesso linguaggio.

[LIBRO: pag. 51]
___
##### Esempi di trasformazione di un DFA in un'espressione regolare

In questo paragrafo, vedremo due esempi di applicazione dei procedimenti visti [[ACC_02 - Automi#Equivalenza tra espressioni regolari e automi finiti|poco fa]], in cui andremo dunque a **trasformare dei DFA nelle espressioni regolari equivalenti**. Partiamo da un DFA molto semplice, costituito da 2 stati:

![[trasformazione_dfa_regex_esempio1.png]]

Il primo passo sarà trasformare tale DFA in un GNFA equivalente: per fare ciò, aggiungiamo un nuovo stato iniziale $s$ e un nuovo stato accettante $a$, sostituiamo la doppia etichetta dell'arco uscente e rientrante in $2$ con un'unica etichetta rappresentante l'unione dei simboli di partenza, ossia $a\cup b$, e aggiungiamo i vari archi etichettati con $\emptyset$. Fare ciò ci porta ad avere il seguente GNFA (nel grafo si omettono gli archi etichettati con $\emptyset$, ma ciò non vuol dire che non siano presenti):

![[trasformazione_dfa_regex_esempio2.png]]

Cominciamo dunque a ridurre il GNFA, applicando la procedura $CONVERT$: avendo il GNFA $k=4$ stati, dovremo procedere con l'estrazione di uno stato e la susseguente modifica dell'automa. Estraiamo $2$, e aggiorniamo di conseguenza gli archi restanti: nel grafo appena visto, l'arco tra $1$ e $a$ aveva come etichetta $\emptyset$, ma visto che $2$ rappresentava un "ponte" tra questi due stati ora l'etichetta di tale arco diventerà $b(a\cup b)^*$ (otteniamo questo risultato applicando la formula vista nel passaggio 2 della procedura: indicando $q_{i}$ con $1$, $q_{j}$ con $a$ e $q_{rip}$ con $2$, abbiamo che $R_{1}=b$, $R_{2}=a\cup b$, $R_{3}=\epsilon$ ed $R_{4}=\emptyset$, dunque $(R_{1})(R_{2})^*(R_{3})\cup R_{4}=b(a\cup b)^*$). Il nuovo GNFA ottenuto in seguito a questo passaggio è il seguente:

![[trasformazione_dfa_regex_esempio3.png]]

Avendo ora $k=3$, applichiamo nuovamente la stessa procedura: stavolta, l'unico stato eliminabile sarà $1$, e seguendo gli stessi passaggi si ha che l'arco tra $s$ e $a$, precedentemente etichettato con $\emptyset$, sarà ora associato all'espressione regolare $a^*b(a\cup b)^*$, il che porta il GNFA nella seguente forma:

![[trasformazione_dfa_regex_esempio4.png]]

Ora, dato che il GNFA ha $k=2$ stati, rientriamo nel caso base della procedura $CONVERT$, motivo per cui l'espressione regolare equivalente al GNFA, e dunque anche al DFA di partenza, sarà proprio $a^*b(a\cup b)^*$.

Di seguito, vediamo i vari passaggi schematizzati per la risoluzione di un altro esempio un po' più complesso, stavolta con un DFA avente 3 stati:

![[trasformazione_dfa_regex_esempio5.png]]
___
## Linguaggi non regolari

Come abbiamo anticipato [[ACC_02 - Automi#Definizione formale di computazione|in precedenza]], **non tutti i linguaggi sono regolari**, dunque esistono alcuni linguaggi che non possono essere riconosciuti da alcun automa finito. Consideriamo, ad esempio, il seguente linguaggio $A$:
$$A=\{0^n 1^n\,|\,n\ge 0\}$$
ossia l'insieme delle stringhe composte dalla concatenazione tra un certo numero di $0$ e, successivamente, quello stesso numero di $1$. Se provassimo a [[ACC_02 - Automi#Progettare un automa finito|progettare un automa finito]] che riconosca $A$, notiamo subito che l'automa avrebbe bisogno di ricordare per tutta la computazione il numero di $0$ consecutivi letti, in modo da poter poi confrontare tale numero con quello degli $1$ consecutivi letti; dato, però, che non vi è un limite superiore al valore di $n$, l'automa potrebbe dover tenere traccia di un numero infinito di possibilità, il che è ovviamente impossibile con un automa finito.

In questo paragrafo, approfondiremo come **dimostrare che un linguaggio non è regolare**.

##### Pumping Lemma

La tecnica che utilizzeremo per dimostrare la non regolarità di un linguaggio deriva da un teorema sui linguaggi regolari, il cosiddetto "**Pumping Lemma**". Tale teorema, sostanzialmente, afferma che ogni linguaggio regolare ha una particolare proprietà; dunque, se riusciamo a dimostrare che un determinato linguaggio non ha tale proprietà, potremo essere sicuri del fatto che esso non sia regolare. Vediamo subito l'enunciato di questo Pumping Lemma:

> Se $A$ è un linguaggio regolare, allora esiste un numero $p$ (chiamato "**lunghezza di pumping**") tale per cui, se $w$ è una qualsiasi stringa in $A$ lunga almeno $p$ simboli, allora $w$ può essere divisa in tre parti $w=xyz$ che soddisfano le seguenti condizioni:
> 1. per ogni $i\ge 0$, $xy^iz\in A$;
> 2. $|y|> 0$;
> 3. $|xy|\le p$.

Nella divisione di $w$ nelle sotto-stringhe $xyz$, $x$ o $z$ potrebbero anche consistere nella stringa vuota $\epsilon$, ma ciò non è possibile per $y$, dato che la condizione $2$ del Pumping Lemma afferma che la lunghezza di $y$ debba essere maggiore di 0. La condizione $3$, invece, impone che le sotto-stringhe $x$ e $y$, insieme, debbano avere al più lunghezza pari alla lunghezza di pumping $p$.

Ora, **dimostriamo la correttezza del Pumping Lemma**. Consideriamo un automa $M=(Q,\,\Sigma,\,\delta,\,q_{1},\,F)$ tale per cui $L(M)=L$, dunque con $L$ che è a tutti gli effetti un [[ACC_02 - Automi#Definizione formale di computazione|linguaggio regolare]], e indichiamo con $p$ il numero di stati di $M$ ($p=|Q|$); inoltre, sia $w=w_{1}w_{2}\dots w_{n}\in L$ una stringa di lunghezza $n$ del linguaggio $L$, con $n\ge p$. Indichiamo con $r_{1}r_{2}\dots r_{n+1}$ la sequenza di stati attraversati da $M$ processando l'input $w$, in modo che per ogni $1\le i\le n$ valga che $\delta(r_{i},\,w_{i})=r_{i+1}$ (banalmente, sappiamo che $r_{1}=q_{1}$, ossia lo stato iniziale di $M$): siccome $n+1\ge p+1$, possiamo affermare con sicurezza che all'interno della sequenza di stati $r_{1}r_{2}\dots r_{n+1}$ ci deve essere almeno uno stato ripetuto; chiameremo la prima occorrenza di tale stato $r_{j}$, e la sua seconda occorrenza $r_{l}$. Dato che $r_{l}$ si presenta necessariamente tra le prime $p+1$ posizioni della sequenza di stati che inizia in $r_{1}$, possiamo affermare che $l\le p+1$. Scomponiamo, a questo punto, $w$ nelle 3 componenti $xyz$:
1. $x=w_{1}\dots w_{j-1}$;
2. $y=w_{j}\dots w_{l-1}$;
3. $z=w_{l}\dots w_{n}$.

In altre parole, $x$ porterà $M$ dallo stato iniziale $r_{1}$ alla prima occorrenza $r_{j}$ dello stato ripetuto, $y$ porterà $M$ da $r_{j}$ alla seconda occorrenza $r_{l}$ dello stato ripetuto, e $z$ porterà $M$ da $r_{l}$ allo stato $r_{n+1}$, che sarà sicuramente uno stato accettante dato che $w\in L$. Ciò implica che $M$ accetterà anche qualsiasi stringa della forma $xy^iz$, con $i\ge 0$, dato che un qualsiasi numero di occorrenze consecutive della sotto-stringa $y$ lascerà sempre l'automa $M$ nello stesso stato; al tempo stesso, dato che sappiamo che $j\neq l$, ossia che $r_{j}$ e $r_{l}$ sono due occorrenze ben distinte dello stesso stato, banalmente è vero anche che $|y|> 0$; infine, avendo stabilito che $l\le p+1$, possiamo affermare anche che $|xy|=l-1\le p$. Sono dunque verificate tutte e 3 le condizioni del Pumping Lemma, e ne abbiamo così dimostrato la correttezza.
___
##### Applicazioni del Pumping Lemma

Come anticipato a inizio paragrafo, **il [[ACC_02 - Automi#Pumping Lemma|Pumping Lemma]] può essere usato per dimostrare che un linguaggio non è regolare**. Per fare ciò su un certo linguaggio $A$, tipicamente si segue il seguente iter:
1. assumere, per assurdo, che $A$ sia regolare;
2. utilizzare il Pumping Lemma per assicurare l'esistenza di una lunghezza di pumping $p$ tale per cui tutte le stringhe di lunghezza maggiore o uguale a $p$ in $A$ rispettino le 3 condizioni dello stesso;
3. trovare una stringa $w$ in $A$ con lunghezza maggiore o uguale a $p$ ma che non rispetta le condizioni del Pumping Lemma, e si dimostri ciò considerando tutti i modi possibili di dividere $w$ nelle tre componenti $xyz$ (tipicamente, per ciascuna di queste divisioni, si potrà trovare un valore $i$ tale per cui $xy^iz\not\in A$);
4. l'esistenza di $w$ contraddice l'ipotesi fatta al punto $1$, motivo per cui $A$ non può essere regolare.

La corretta esecuzione del punto $3$ richiede un po' di ragionamento creativo, e potrebbe essere possibile provare diversi candidati prima di trovare una stringa $w$ che permetta di proseguire la dimostrazione con successo. Il segreto sta nel **provare stringhe di $A$ che sembrino esibire "l'essenza" della sua non regolarità**. Per capire meglio cosa si intende con ciò, vediamo alcuni **esempi di applicazione del Pumping Lemma**.

Consideriamo, ad esempio, il linguaggio $A=\{0^n 1^n\,|\,n\ge 0\}$, che abbiamo già intravisto a inizio paragrafo, e dimostriamo che non sia regolare. Procedendo per assurdo, assumiamo inizialmente che $A$ sia regolare. Consideriamo, a questo punto, una stringa $w=0^p 1^p$, dove $p$ è la lunghezza di pumping: essendo $w$ una stringa del linguaggio $A$, ed avendo $w$ lunghezza maggiore di $p$, il Pumping Lemma ci assicura che $w$ potrà essere divisa in tre componenti $xyz$, tali che per ogni $i\ge 0$ si ha che $xy^iz\in A$. Per dimostrare come ciò sia impossibile, consideriamo i tre possibili casi per $y$:
- se $y$ è composta solo da simboli $0$, duplicare $y$ anche solo una volta per ottenere, ad esempio, la stringa $xyyz$ (dunque, considerando $i=2$) porta a una stringa che contiene più $0$ che $1$, ma ciò non è possibile per una stringa di $A$, dunque in questo caso $xy^iz\not\in A$;
- se $y$ è composta solo da simboli $1$, si arriva alla stessa contraddizione vista al punto precedente ma centrata sul simbolo $1$, dunque in questo caso $xy^iz\not\in A$;
- se $y$ è composta sia da simboli $0$ che da simboli $1$, per fare in modo che $xyz$ sia contenuta in $A$ essa deve necessariamente presentarsi nella forma $0^j 1^k$, con $j,\,k\ge 1$, tuttavia ciò implica che considerando ad esempio la stringa $xyyz$ (dunque, considerando $i=2$) si avrà un certo numero di $1$ compreso tra due sotto-sequenze di simboli $0$, ma ciò non è possibile per una stringa di $A$, dunque in questo caso $xy^iz\not\in A$.

Avendo dimostrato che si avrebbe una contraddizione in ogni possibile forma di $y$, abbiamo dimostrato anche la falsità dell'ipotesi per assurdo iniziale, e dunque possiamo affermare che il linguaggio $A$ non è regolare.



[LIBRO: pag. 55 - 56]
___