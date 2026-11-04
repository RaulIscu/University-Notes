Uno dei problemi più ricorrenti nell'ambito dell'informatica, e dunque da risolvere mediante [[IAA_01 - Introduzione#Algoritmi e problem-solving|algoritmi]], è quello dell'**ordinamento** di un insieme di elementi.

Gli algoritmi che affrontano il problema dell'ordinamento vengono detti, banalmente, "**algoritmi di ordinamento**", e sono definiti come **algoritmi capaci di ordinare gli elementi di un insieme in base a una certa relazione d'ordine**, definita sull'insieme stesso. Per semplicità di trattazione, nell'affrontare questa categoria di algoritmi supporremo di avere **$n$ numeri interi** da ordinare, tutti contenuti in un **array** i cui indici vanno da $0$ a $n-1$; ciononostante, in problemi reali i dati da ordinare possono essere molto più complessi.

## Algoritmi di ordinamento naif

In questo paragrafo, andremo a trattare di tre algoritmi che potremmo inserire nella categoria degli "**algoritmi di ordinamento naif**": si tratta, sostanzialmente, di algoritmi di ordinamento molto semplici a livello di funzionamento, che riescono nel loro intento ma che non lo fanno in modo particolarmente efficiente. In questa sezione, i tre algoritmi che andremo ad analizzare sono:
- l'**[[IAA_06 - Algoritmi di ordinamento#Insertion Sort|Insertion Sort]]**;
- il **[[IAA_06 - Algoritmi di ordinamento#Selection Sort|Selection Sort]]**;
- il **[[IAA_06 - Algoritmi di ordinamento#Bubble Sort|Bubble Sort]]**.

##### Insertion Sort

L'algoritmo "**Insertion Sort**", o di "**ordinamento per inserzione**", può essere intuitivamente paragonato al modo in cui si tende a ordinare un mazzo di carte: partendo da un mazzo disordinato e da un "mazzo vuoto", inseriamo una carta alla volta dal primo nel secondo cercando di volta in volta il punto giusto dove inserirla; seguendo questo procedimento a ogni passaggio, avremo assicurato che le carte si troveranno in ordine, e lo stesso principio viene applicato per l'Insertion Sort.

Nel caso di tale algoritmo, però, gli $n$ elementi da ordinare sono inizialmente contenuti in un array e l'ordinamento avviene al suo interno (per continuare con il paragone, si può pensare all'ordinamento di un mazzo di carte tenendo il mazzo in mano): il problema diventa, dunque, **trovare la posizione giusta in cui "inserire" ciascun elemento**, e ciò viene fatto **estraendo l'elemento da reinserire e spostando verso destra tutti gli elementi maggiori di esso**, finché non si raggiungerà un elemento minore di quello considerato e che, dunque, dovrà restare alla sua sinistra, indicando così la sua posizione finale.

Per natura dell'algoritmo, **gli elementi che si trovano alla sinistra di quello considerato saranno sempre già ordinati tra loro**. Dunque, si può affermare il seguente "**invariante**", ossia una proposizione che è sempre vera indipendentemente dalle manipolazioni effettuate dall'algoritmo a ogni iterazione:

> Ad ogni iterazione $i$, gli elementi con indice minore di $i$ (ossia a sinistra dell'elemento considerato) sono già ordinati, mentre gli elementi con indice maggiore di $i$ (ossia a destra dell'elemento considerato) sono ancora da ordinare.

Dunque, ad ogni iterazione, aumenta di $1$ la dimensione della porzione ordinata dell'array, finché l'intero array non sarà ordinato.

Per comprendere meglio il funzionamento di questo algoritmo, vediamo un **esempio**. Supponiamo di avere l'array $[5,\,2,\,1,\,4,\,3]$, e di volerlo ordinare seguendo i ragionamenti appena spiegati. Innanzitutto, notiamo che un array di un solo elemento è sempre già ordinato, dunque possiamo partire dal secondo elemento (indice $j=1$): si "estrae" tale elemento, ossia $2$, e si spostano a destra tutti gli elementi maggiori di lui, ossia $5$; fatto ciò, possiamo reinserire il $2$ nell'array. Dopo la prima iterazione dell'algoritmo, l'array assume ora la seguente forma:
$$[2,\,5,\,1,\,4,\,3]$$
Rifacciamo lo stesso procedimento con $j=2$, ossia prendendo l'elemento $1$: in questo caso, vengono spostati a destra sia $2$ che $5$, portando $1$ a diventare il nuovo primo elemento dell'array, che dopo la seconda iterazione assume la seguente forma:
$$[1,\,2,\,5,\,4,\,3]$$
Ora, con $j=3$, si considera l'elemento $4$: l'unico elemento minore di $4$, all'interno della porzione ordinata dell'array, è $5$, dunque verrà spostato a destra solo lui, mentre $4$ assumerà la sua posizione precedente. A questo punto, dopo la terza iterazione, si ha il seguente array:
$$[1,\,2,\,4,\,5,\,3]$$
Infine, passiamo a considerare l'indice $j=4$, e dunque l'elemento $3$: vengono spostati a destra $4$ e $5$, inserendo $3$ all'indice $2$ e rendendo finalmente l'array completamente ordinato:
$$[1,\,2,\,3,\,4,\,5]$$

Di seguito, lo **pseudocodice** dell'algoritmo di Insertion Sort:

```
def Insertion_Sort(A):
	for j in range(1, len(A)):
		x = A[j]
		i = j - 1
		
		while (i >= 0 and A[i] > x):
			A[i + 1] = A[i]
			i = i - 1
		
		A[i + 1] = x
```

Ora, cerchiamo di trovare il **[[IAA_03 - Costo computazionale#Come calcolare il costo computazionale di un algoritmo?|costo computazionale]]** dell'algoritmo di Insertion Sort. Innanzitutto, la totalità del codice dell'algoritmo si trova all'interno di un ciclo `for`, che eseguirà $n-1$ iterazioni (ricordiamo che $n$ è il numero di elementi contenuti nell'array $A$); ogni iterazione $j$ di questo ciclo `for` esterno prevederà l'esecuzione di alcune [[IAA_03 - Costo computazionale#Come calcolare il costo computazionale di un algoritmo?|istruzioni elementari]], dunque di costo $\Theta(1)$, e di un certo numero di iterazioni del ciclo `while` interno, che può essere diverso in base ai valori contenuti nell'array $A$. In particolare, identificando con $t_{j}$ il numero di volte che viene verificata la condizione iniziale del `while`, possiamo identificare un caso peggiore e un caso migliore:
- il **caso migliore** si verifica quando **l'array è già ordinato**, dunque quando non devono essere effettuati spostamenti e perciò la condizione iniziale del `while` non è mai verificata, caso in cui si ha $t_{j}=1$ per ogni $j$;
- il **caso peggiore** si verifica quando **l'array è ordinato al contrario**, dunque quando si deve effettuare il numero massimo di spostamenti e perciò si ha $t_{j}=j$ per ogni $j$.

Dato il costo complessivo $T(n)$ dell'algoritmo, che risulta essere:
$$T(n)=\sum_{j\,=\,1}^{n\,-\,1}(\Theta(1)+t_{j}\,\Theta(1)+\Theta(1))+\Theta(1)$$
possiamo dunque **quantificare il costo computazionale dell'Insertion Sort nel caso migliore e nel caso peggiore**. Nel **caso migliore**, dunque avendo $t_{j}=1$ per ogni $j$, il costo computazionale risulta essere:
$$T(n)\,=\,\sum_{j\,=\,1}^{n\,-\,1}\Theta(1)+\Theta(1)\,=\,\Theta(n)+\Theta(1)\,=\,\Theta(n)$$
Invece, nel **caso peggiore**, dunque avendo $t_{j}=j$ per ogni $j$, il costo computazionale risulta essere:
$$T(n)\,=\,\sum_{j\,=\,1}^{n\,-\,1}(\Theta(1)+\Theta(j))\,=\,\Theta(n)+\Theta(n^{2})\,=\,\Theta(n^{2})$$
Chiariamo un punto: dato che i costi asintotici dell'algoritmo nel caso migliore e nel caso peggiore sono diversi, si può affermare che l'Insertion Sort è un esempio di **algoritmo "input-sensitive"**. In contesti del genere, si tende a dare più importanza al costo previsto nel caso peggiore, dato che rappresenta appunto un costo "limite" per l'algoritmo, mentre prendere per buono il costo del caso migliore rappresenterebbe una previsione fin troppo ottimista e irrealistica.
___
##### Selection Sort

L'algoritmo "**Selection Sort**", o di "**ordinamento per selezione**", funziona nel modo seguente: alla prima iterazione, si cerca l'elemento minimo dell'intero array e lo si scambia con quello che si trova alla prima posizione dell'array; alla seconda iterazione, si cerca il minimo nelle posizioni dalla seconda all'ultima (incluse), e lo si scambia con l'elemento che si trovava nella seconda posizione; e così via. Dunque, possiamo formulare il medesimo invariante individuato per l'[[IAA_06 - Algoritmi di ordinamento#Insertion Sort|Insertion Sort]]:

> Ad ogni iterazione $i$, gli elementi con indice minore di $i$ (ossia a sinistra dell'elemento considerato) sono già ordinati, mentre gli elementi con indice maggiore di $i$ (ossia a destra dell'elemento considerato) sono ancora da ordinare.

Le differenze principali tra Selection Sort e Insertion Sort sono due:
- nell'Insertion Sort, si prendono gli elementi dell'array nell'ordine in cui si trovano inizialmente, e si sposta ciascuno di essi nella posizione corretta, mentre nel Selection Sort **ad essere spostato è sempre il minimo del sotto-array non ancora ordinato**, che verrà scambiato con la posizione $i$ corrispondente all'iterazione in cui ci si trova;
- nell'Insertion Sort avviene un numero relativamente elevato di scambi, mentre nel Selection Sort si esegue **un unico scambio per elemento**, anche se ciò prevede che venga sempre "scansionato" tutto il sotto-array non ancora ordinato per ogni elemento da scambiare (dunque, il Selection Sort risulta essere più conveniente dell'Insertion Sort principalmente quando l'operazione di scambio risulta molto costosa).

Per comprendere meglio il funzionamento di questo algoritmo, vediamo un **esempio**. Supponiamo di avere l'array $[5,\,2,\,1,\,4,\,3]$, e di volerlo ordinare seguendo i ragionamenti appena spiegati. Nella prima iterazione (si considera $i=0$), si considera l'intero array e dunque si cerca l'elemento più piccolo tra tutti quelli contenuti nello stesso: nel nostro esempio, tale elemento è $1$, che viene dunque scambiato con l'elemento nella posizione $i=0$, ossia $5$, portando l'array ad assumere la seguente forma:
$$[1,\,2,\,5,\,4,\,3]$$
Ora, per la seconda iterazione, consideriamo $i=1$, e cerchiamo dunque il minimo del sotto-array che va dalla seconda all'ultima posizione: in questo caso, il minimo è $2$, che si trova già nella posizione desiderata, quindi non saranno necessari altri scambi. Passiamo così alla terza iterazione, in cui consideriamo $i=2$: il minimo del sotto-array che va dalla terza all'ultima posizione è $3$, dunque si scambia tale numero con quello presente nella posizione $i=2$, ossia $5$, portando l'array nella forma:
$$[1,\,2,\,3,\,4,\,5]$$
Notiamo che, a questo punto, l'array risulta già essere completamente ordinato, dunque le ultime due iterazioni non porteranno ad alcun risultato visibile (pur venendo comunque eseguite).

Di seguito, lo **pseudocodice** dell'algoritmo di Selection Sort:

```
def Selection_Sort(A):
	n = len(A)
	
	for i in range(n - 1):
		m = i
		
		for j in range(i + 1, n):
			if (A[j] < A[m]):
				m = j
			
		A[i], A[m] = A[m], A[i]
```

Notiamo, analizzando lo pseudocodice di questo algoritmo, che a differenza dell'Insertion Sort **il [[IAA_03 - Costo computazionale#Come calcolare il costo computazionale di un algoritmo?|costo computazionale]] non dipende in alcun modo dalla distribuzione iniziale degli elementi nell'array**, dato che comunque si dovrà scansionare a ogni iterazione tutto il sotto-array non ancora ordinato, anche se l'array $A$ risulta ordinato in partenza e dunque il minimo si troverà sempre già nella posizione corretta. Possiamo, di conseguenza, trovare un costo computazionale generale e complessivo per l'algoritmo:
$$\begin{align} T(n)\,&=\,\Theta(1)+\sum_{i\,=\,0}^{n\,-\,2}(\Theta(1)+(n-i)\Theta(1)+\Theta(1))\\&=\,\Theta(1)+\sum_{i\,=\,0}^{n\,-\,2}(\Theta(1)+(n-i)\Theta(1))\\&=\,\Theta(1)+\Theta(n)+\Theta(n^{2})\\&=\,\Theta(n^{2}) \end{align}$$
Si deduce che **il Selection Sort non è un algoritmo input-sensitive**.
___
##### Bubble Sort

L'algoritmo "**Bubble Sort**", o di "**ordinamento a bolle**", ha un funzionamento molto semplice, ma sostanzialmente diverso da [[IAA_06 - Algoritmi di ordinamento#Insertion Sort|Insertion Sort]] e [[IAA_06 - Algoritmi di ordinamento#Selection Sort|Selection Sort]]: in parole povere, l'algoritmo **ispeziona, una dopo l'altra, ogni coppia di elementi adiacenti dell'array $A$, e se l'ordine interno alla coppia è sbagliato scambia i due elementi considerati**; tale procedimento viene, sostanzialmente, ripetuto finché non si garantisce che non ci sono più coppie di elementi adiacenti nell'ordine sbagliato. Si precisa che tale procedimento **scorre l'array da destra verso sinistra**, e dunque possiamo dedurre, logicamente, che anche per il Bubble Sort vale lo stesso invariante visto in precedenza:

> Ad ogni iterazione $i$, gli elementi con indice minore di $i$ (ossia a sinistra dell'elemento considerato) sono già ordinati, mentre gli elementi con indice maggiore di $i$ (ossia a destra dell'elemento considerato) sono ancora da ordinare.

Per comprendere meglio il funzionamento di questo algoritmo, vediamo un **esempio**. Supponiamo di avere l'array $[5,\,2,\,1,\,4,\,3]$, e di volerlo ordinare seguendo i ragionamenti appena spiegati. Si parte considerando l'ultima coppia di elementi, dunque $(4,\,3)$: si trovano nell'ordine sbagliato, dunque procediamo a scambiarli, portando l'array nella seguente forma:
$$[5,\,2,\,1,\,3,\,4]$$
Ora, si considera la penultima coppia, ossia $(1,\,3)$, e notiamo che questa coppia rispetta, invece, l'ordine crescente, dunque rimarrà invariata. Lo stesso non si può dire della coppia $(2,\,1)$, che dovrà essere "ribaltata" portando l'array ad assumere la seguente forma:
$$[5,\,1,\,2,\,3,\,4]$$
Possiamo a questo punto terminare il primo "giro" dell'array analizzando la coppia $(5,\,1)$, che naturalmente si trova in ordine sbagliato e che perciò dovrà essere scambiata, risultando nella seguente situazione:
$$[1,\,5,\,2,\,3,\,4]$$
A questo punto, notiamo che è finita la prima iterazione ($i=1$) dell'algoritmo e che, come previsto dall'invariante, si ha che il sotto-array di lunghezza $i$ nella parte sinistra dell'array $A$, ossia $[1]$, è ordinato; procediamo dunque alla seconda iterazione ($i=2$), in seguito alla quale l'array si presenterà così:
$$[1,\,2,\,5,\,3,\,4]$$
Ora la parte ordinata ha lunghezza $i=2$, e corrisponde al sotto-array $[1,\,2]$. Procedendo in modo analogo, si ha che dopo la terza iterazione l'array diventa:
$$[1,\,2,\,3,\,5,\,4]$$
mentre dopo la quarta iterazione arriviamo finalmente all'array ordinato:
$$[1,\,2,\,3,\,4,\,5]$$
Di seguito, lo **pseudocodice** dell'algoritmo di Bubble Sort:

```
def Bubble_Sort(A):
	n = len(A)

	for i in range(n):
		for j in range(n - 1, i, -1):     # scorre gli indici dall'ultimo al primo
			if (A[j] < A[j - 1]):
				A[j], A[j - 1] = A[j - 1], A[j]			
```

Anche in questo caso, notiamo subito che si tratta di un **algoritmo non input-sensitive**, dunque potremo stimare un [[IAA_03 - Costo computazionale#Come calcolare il costo computazionale di un algoritmo?|costo computazionale]] che non dipenda da un caso migliore e un caso peggiore. In particolare, il costo $T(n)$ dell'algoritmo di Bubble Sort risulta essere il seguente:
$$\begin{align} T(n)\,&=\,\Theta(1)+\sum_{i\,=\,0}^{n\,-\,1}(n-1-i)\,\Theta(1)\\&=\,\Theta(1)+\Theta(n^{2})\\&=\,\Theta(n^{2}) \end{align}$$
___
## Complessità minima di un ordinamento

Dopo aver analizzato i tre [[IAA_06 - Algoritmi di ordinamento#Algoritmi di ordinamento naif|algoritmi di ordinamento naif]] più comuni, si può notare che **tutti hanno un [[IAA_03 - Costo computazionale|costo computazionale]] che tende a crescere come il quadrato del numero di elementi da ordinare**, e dunque che hanno un costo in $\Theta(n^{2})$ (in realtà, sarebbe più preciso dire che per l'algoritmo di [[IAA_06 - Algoritmi di ordinamento#Insertion Sort|Insertion Sort]] ciò vale solo nel caso peggiore, ma come già anticipato nel calcolo del costo di un algoritmo si dà sempre priorità ad esso, dunque la proposizione precedente rimane valida). Sorge spontanea una domanda: **è possibile ordinare in modo più efficiente?** E se sì, **c'è un limite all'efficienza di un algoritmo di ordinamento?** La seconda domanda, più complessa e interessante della prima, chiede sostanzialmente di **stabilire un limite di costo computazionale al di sotto del quale nessun algoritmo di ordinamento possa scendere**.

Prima di continuare, chiariamo un aspetto che può sembrare banale ma risulta in realtà fondamentale nella nostra trattazione: gli algoritmi di ordinamento che abbiamo considerato finora, così come quelli a cui rivolgiamo la nostra curiosità nel rispondere al quesito, sono **algoritmi di ordinamento basati su confronti tra coppie di elementi**.

Per poter rispondere alla domanda che ci siamo posti, possiamo utilizzare il cosiddetto "**albero di decisione**". Si tratta di un modo per **rappresentare tutte le "strade" che la computazione di un algoritmo può intraprendere**, sulla base dei possibili esiti dei confronti previsti dall'algoritmo stesso. Ora, ricordandoci che si stanno trattando algoritmi di ordinamento basati su confronti tra coppie di elementi, sappiamo che **ogni confronto ha due esiti possibili**: o il confronto è verificato, o il confronto non è verificato. Da questa osservazione, possiamo identificare l'albero di decisione come un **[[IAA_05 - Ricorsione#Metodo dell'albero|albero binario]]**, che ha le seguenti proprietà:
- l'albero rappresenta tutti i possibili confronti che vengono effettuati dall'algoritmo, ed essendo un albero binario **ogni nodo interno ha esattamente due figli**;
- **ogni nodo interno rappresenta un singolo confronto**, e di conseguenza **i due figli di ogni nodo interno rappresentano i due possibili esiti del confronto** ad esso associato;
- **ogni foglia rappresenta una possibile soluzione del problema**, ossia nel nostro contesto una specifica permutazione della sequenza di elementi ricevuta in input inizialmente.

Supponiamo, ad esempio, di avere un array $A$ di $3$ elementi $a$, $b$ e $c$, e di voler rappresentare l'albero di decisione relativo all'applicazione dell'algoritmo di [[IAA_06 - Algoritmi di ordinamento#Insertion Sort|Insertion Sort]] su un array del genere. Si potrebbe costruire il seguente albero:

![[alberodidecisione_esempio.png]]

Naturalmente, indifferentemente dall'ordine in cui si presentano i tre elementi, l'applicazione di un algoritmo di ordinamento ben progettato porterà sempre alla soluzione corretta (in questo esempio, $abc$); infatti, si precisa che l'albero di decisione non rappresenta interamente un "diagramma di flusso" dell'algoritmo, ma piuttosto una rappresentazione grafica di tutti gli scenari possibili in base ai confronti previsti dall'algoritmo.

**Eseguire l'algoritmo di ordinamento corrisponde a scendere lungo l'albero di decisione andando dalla radice alla foglia che contiene la permutazione corretta**, ossia quella in cui gli elementi considerati sono correttamente ordinati: per la natura dell'albero di decisione, **la lunghezza di tale cammino rappresenta il numero di confronti necessari per trovare la soluzione**. Va da sé, dunque, che la lunghezza del percorso più lungo dalla radice ad una foglia (ossia l'**altezza** dell'albero binario) rappresenta il numero di confronti che l'algoritmo deve effettuare nel caso peggiore. Da tutta questa catena di ragionamenti, si deduce infine che **trovare una limitazione al costo computazionale** (nel caso peggiore) **di un qualsiasi algoritmo di ordinamento basato su confronti equivale a determinare una limitazione inferiore all'altezza dell'albero di decisione**.

Ora, dato che la soluzione del problema potrebbe corrispondere a una qualsiasi delle permutazioni degli $n$ elementi presi in input dall'algoritmo, sappiamo che ci sono $n!$ "soluzioni" possibili al problema. D'altra parte, un albero binario di altezza $h$ non può contenere più di $2^{h}$ foglie: dato che sono proprio le foglie dell'albero di decisione a corrispondere alle soluzioni possibili, deve necessariamente valere che:
$$2^{h}\ge n!\,\,\,\Rightarrow\,\,\,h\ge \log n!$$
Sfruttando una delle [[IAA_02 - Notazione asintotica#Sommatorie notevoli|sommatorie notevoli]] viste qualche capitolo fa, sappiamo che:
$$\log n! = \sum_{i\,=\,1}^{n}\log i=\Theta(n\,\log n)$$
Dunque, avendo che $h\ge \Theta(n\,\log n)$, si deduce che:

> Il costo computazionale di qualunque algoritmo di ordinamento basato su confronti è in $\Omega(n\,\log n)$.

Possiamo dimostrare quanto appena detto ragionando sul significato di $\log n!$:
$$\log n!\,=\,\sum_{i\,=\,1}^{n}\log i\,=\,\sum_{i\,=\,1}^{\frac{n}{2}}\log i+\sum_{i\,=\,\frac{n}{2}\,+\,1}^{n}\log i$$
e affermiamo che vale sicuramente la seguente disuguaglianza:
$$\sum_{i\,=\,1}^{\frac{n}{2}}\log i+\sum_{i\,=\,\frac{n}{2}\,+\,1}^{n}\log i\,\ge\,\sum_{i\,=\,1}^{\frac{n}{2}}\log i+\sum_{i\,=\,\frac{n}{2}\,+\,1}^{n}\log \frac{n}{2}$$
Concentrandoci sulle seconde sommatorie di entrambi i membri della disuguaglianza (le prime sono identiche), vale che:
$$\sum_{i\,=\,\frac{n}{2}\,+\,1}^{n}\log i\,\ge\,\sum_{i\,=\,\frac{n}{2}\,+\,1}^{n}\log \frac{n}{2}$$
disuguaglianza che è sicuramente vera dato che la sommatoria presente al secondo membro somma logaritmi il cui argomento non dipende da $i$, e coincide sempre con $\frac{n}{2}$, tuttavia notiamo che nella sommatoria al primo membro, che somma invece logaritmi dipendenti dal valore di $i$, quest'ultima parte da $\frac{n}{2}+1$, e dunque ogni valore di $\log i$ sarà sicuramente maggiore di $\log \frac{n}{2}$. Ora, la sommatoria al secondo membro può essere sviluppata come segue:
$$\sum_{i\,=\,\frac{n}{2}\,+\,1}^{n}\log \frac{n}{2}\,=\,\left( n-\left( \frac{n}{2}+1 \right) +1\right)\cdot \log \frac{n}{2}\,=\, \frac{n}{2}\,\log \frac{n}{2}\,=\,\frac{n}{2}(\log n-\log 2)\,=\,\frac{n}{2}\,\log n-\frac{n}{2}$$
A livello di notazione asintotica, si può trovare che $\frac{n}{2}\log n-\frac{n}{2}$ è in $\Theta(n\,\log n)$, ed essendo $\log n!\ge\Theta(n\,\log n)$ e $h\ge \log n!$, abbiamo dimostrato che $h=\Omega(n\,\log n)$.
___
## Algoritmi di ordinamento avanzati

In questo paragrafo, studieremo tre algoritmi di ordinamento più avanzati di quelli visti [[IAA_06 - Algoritmi di ordinamento#Algoritmi di ordinamento naif|un paio di paragrafi fa]], e al tempo stesso anche più efficienti: essi, infatti, **raggiungono il costo computazionale [[IAA_06 - Algoritmi di ordinamento#Complessità minima di un ordinamento|minore possibile]] per un algoritmo di ordinamento basato su confronti** (in particolare, il Merge Sort e l'Heap Sort presentano questa proprietà anche nel loro caso peggiore, mentre il Quick Sort solo nel caso "medio"). I tre algoritmi che tratteremo in questo paragrafo sono:
- il **[[IAA_06 - Algoritmi di ordinamento#Merge Sort|Merge Sort]]**;
- il **[[IAA_06 - Algoritmi di ordinamento#Quick Sort|Quick Sort]]**;
- l'**[[IAA_06 - Algoritmi di ordinamento#Heap Sort|Heap Sort]]**.

##### Merge Sort

L'algoritmo "**Merge Sort**", o di "**ordinamento per fusione**", è un **[[IAA_05 - Ricorsione#Cos'è un algoritmo ricorsivo?|algoritmo ricorsivo]]** che adotta una strategia detta "**divide et impera**", che può essere descritta nei seguenti passaggi:
- il problema complessivo viene suddiviso in sotto-problemi di dimensione inferiore;
- i vari sotto-problemi vengono risolti individualmente;
- le soluzioni dei sotto-problemi vengono ricomposte per ottenere la soluzione del problema complessivo.

Nel contesto del nostro algoritmo, questa strategia si traduce nei seguenti passaggi principali:
1. l'array $A$ di $n$ elementi viene diviso in due sotto-sequenze di $\frac{n}{2}$ elementi ciascuna;
2. le due sotto-sequenze vengono, a loro volta, ordinate ricorsivamente richiamando l'algoritmo stesso su di esse;
3. la ricorsione termina quando la sotto-sequenza risultante dalla chiamata ricorsiva è costituita da un unico elemento, per cui tale sequenza è naturalmente già ordinata;
4. man mano, le varie sotto-sequenze vengono "fuse" in modo ordinato, tornando a formare una sequenza di $n$ elementi ordinata.

Di seguito, lo **pseudocodice** dell'algoritmo di Merge Sort:

```
def Merge_Sort(A, indice_primo, indice_ultimo):
	if (indice_primo < indice_ultimo):
		indice_medio = (indice_primo + indice_ultimo) // 2
		Merge_Sort(A, indice_primo, indice_medio)
		Merge_Sort(A, indice_medio + 1, indice_ultimo)
		Fondi(A, indice_primo, indice_medio, indice_ultimo)
```

Per adesso, si ignori il funzionamento effettivo del sotto-algoritmo `Fondi`, che vedremo tra poco; si tenga presente solo che è il responsabile del passaggio $4$, ossia della "fusione" delle varie sotto-sequenze, e di conseguenza dell'ordinamento delle stesse. Vediamo una schematizzazione di un esempio di applicazione dell'algoritmo di Merge Sort:

![[mergesort_esempio.png]]

In questo schema, le caselle blu corrispondono alle **operazioni di suddivisione dell'array $A$** in più sotto-array, operazioni che avvengono grazie alle chiamate ricorsive dell'algoritmo; le caselle arancioni, invece, corrispondono ai **casi base**, ossia i sotto-array contenenti un unico elemento; infine, le caselle viola corrispondono alle **chiamate al sotto-algoritmo `Fondi`**, che restituiscono sotto-array ordinati sempre più grandi, fino ad arrivare a un array di dimensione $n$.

Dall'analisi dello [[IAA_01 - Introduzione#Pseudocodice|pseudocodice]] visto poco fa, possiamo ottenere un'[[IAA_05 - Ricorsione#Equazioni di ricorrenza|equazione di ricorrenza]] che esprima il [[IAA_03 - Costo computazionale#Come calcolare il costo computazionale di un algoritmo?|costo computazionale]] complessivo $T(n)$ dell'algoritmo di Merge Sort (per adesso, non avendolo approfondito, indichiamo semplicemente con $S(n)$ il costo del sotto-algoritmo `Fondi`):
$$\begin{cases} T(1)=\Theta(1) \\T(n)=\Theta(1)+2T\left( \frac{n}{2} \right) +S(n) \end{cases}$$

Prima di approfondire il funzionamento dell'algoritmo `Fondi`, e di conseguenza il suo costo computazionale $S(n)$, è giusto fare un'osservazione: per come è progettato l'algoritmo di Merge Sort, risulta evidente che sarebbe possibile utilizzare un qualunque altro algoritmo, al posto di `Fondi`, purché sia in grado di restituire una sequenza ordinata partendo da due sotto-sequenze; l'utilizzo dell'algoritmo `Fondi` è tuttavia indicato per la natura estremamente ottimizzata dello stesso, che risulta in un costo computazionale minimo per lo scopo per cui viene utilizzato.

Ora, illustriamo il **funzionamento di `Fondi`**. Esso si basa sul fatto che **le due sotto-sequenze che prende in input sono individualmente ordinate**, proprietà che è sempre rispettata per natura dell'algoritmo di Merge Sort e che permette di arrivare a un meccanismo semplice ma efficace: **il minimo della sequenza complessiva sarà necessariamente il minimo tra il primo elemento della prima sotto-sequenza e il primo elemento della seconda**; una volta trovato il minimo tra questi due elementi, **esso viene inserito nella sequenza complessiva**, rimosso dalla rispettiva sotto-sequenza, e **la stessa operazione viene ripetuta sulle due sotto-sequenze risultanti**; non appena una delle due sotto-sequenze termina i suoi elementi, tutti gli elementi rimasti nell'altra (che sono necessariamente, oltre che già ordinati, tutti maggiori o uguali degli elementi inseriti finora nella sequenza complessiva) vengono aggiunti uno ad uno in coda alla sequenza complessiva. Vediamo, ora, lo pseudocodice di una possibile implementazione di `Fondi`:

```
def Fondi(A, indice_primo, indice_medio, indice_ultimo):
	i, j = indice_primo, indice_medio + 1
	B = []
	
	while (i <= indice_medio and j <= indice_ultimo):
		if (A[i] <= A[j]):
			B.append(A[i])
			i += 1
		else:
			B.append(A[j])
			j += 1
	
	while (i <= indice_medio):
		B.append(A[i])
		i += 1
	
	while (j <= indice_ultimo):
		B.append(A[j])
		j += 1
		
	for i in range(len(B)):
		A[indice_primo + i] = B[i]
```

L'algoritmo `Fondi`, dunque, prende in input l'array iniziale $A$, l'indice di inizio `indice_primo` della sotto-sequenza complessiva da considerare, l'indice medio `indice_medio` che divide quest'ultima nelle due sotto-sequenze ordinate da fondere in modo ordinato, e l'indice di fine `indice_ultimo` della sotto-sequenza complessiva. L'array `B`, inizializzato all'inizio dell'esecuzione di `Fondi`, andrà ad ospitare temporaneamente gli elementi ordinati, prima che essi vengano reinseriti nelle apposite posizioni dell'array $A$ su cui si sta lavorando.

Il primo ciclo `while` controlla, nella sua condizione, che le due sotto-sequenze da fondere abbiano entrambe almeno un elemento rimasto al loro interno, ed esegue concretamente il confronto tra i primi elementi di ciascuna, trovando il minimo tra di essi e aggiungendolo in coda a `B` tramite l'istruzione `B.append`. Non appena una delle due sotto-sequenze esaurisce i propri elementi, l'esecuzione esce dal ciclo appena visto, e incontra i due cicli `while` successivi, andando ad eseguire solamente quello relativo alla sotto-sequenza non ancora esaurita, e aggiungendo in coda a `B`, uno alla volta e in ordine, tutti gli elementi rimasti in tale sotto-sequenza. Infine, viene eseguito l'ultimo ciclo `for`, che non fa altro che inserire gli elementi ordinati (ora contenuti tutti in `B`) nelle posizioni giuste all'interno dell'array $A$.

Avendo ben chiaro il funzionamento di `Fondi`, parliamo ora del suo **costo computazionale $S(n)$**. Andando istruzione per istruzione, troviamo innanzitutto delle istruzioni elementari di costo $\Theta(1)$. Arriviamo così al primo ciclo `while`, che esegue un numero costante di istruzioni elementari per ogni iterazione, e che esegue un numero di iterazioni compreso tra $\frac{n}{2}$ e $n$, dato che scorre almeno una sotto-sequenza di dimensione $\frac{n}{2}$ (nel caso in cui una delle due sotto-sequenze contenga tutti elementi minori del primo elemento dell'altra) e al più due sotto-sequenze di dimensione $\frac{n}{2}$ (nel caso in cui gli elementi della prima e della seconda sotto-sequenza "si alternano" nell'ordinamento); da ciò, deduciamo che il costo computazionale di questo ciclo è in $\Theta(n)$. Passiamo ora ai due cicli `while` successivi, o più precisamente a uno dei due (si ricorda che verrà sempre eseguito al più uno di essi): anch'essi eseguono un numero costante di istruzioni elementari per ogni iterazione, e un numero di iterazioni compreso tra $1$ (se è rimasto un solo elemento nella sotto-sequenza) e $\frac{n}{2}$ (se tutti gli elementi della sotto-sequenza sono ancora presenti): possiamo, quindi, affermare che il suo costo sarà in $O(n)$. Infine, l'ultimo ciclo `for` ha un costo facilmente individuabile di $\Theta(n)$, dato che esegue una singola istruzione elementare per $n$ volte. Da tutte queste considerazioni, possiamo ottenere una formula per il costo complessivo $S(n)$:
$$S(n)=\Theta(1)+\Theta(n)+O(n)+\Theta(n)=\Theta(n)$$
il che porta il costo computazionale $T(n)$ dell'algoritmo di Merge Sort a corrispondere alla seguente equazione di ricorrenza:
$$\begin{cases} T(1)=\Theta(1)\\T(n)=2T\left( \frac{n}{2} \right)+\Theta(n) \end{cases}$$
Per ottenere il costo concreto, possiamo risolvere tale equazione di ricorrenza ad esempio utilizzando il [[IAA_05 - Ricorsione#Metodo principale|metodo principale]]: individuando $a=2$ e $b=2$, e di conseguenza $n^{\log_{b}a}=n^{\log_{2}2}=n$, si trova subito che $f(n)=\Theta(n)$ è in $\Theta(n^{\log_{b}a})=\Theta(n)$, e dunque troviamo che il costo computazionale dell'algoritmo di Merge Sort è:
$$T(n)=\Theta(n\,\log n)$$

Incontrando per la prima volta l'algoritmo di Merge Sort e la sua implementazione, ci si potrebbe fare una domanda: **non è possibile effettuare le operazioni di ordinamento e "fusione" eseguite da `Fondi` in loco**, ossia senza creare ogni volta dei nuovi array dove ospitare temporaneamente gli elementi ordinati? La risposta è **no, a meno che non si voglia aumentare il costo dell'algoritmo**: infatti, eseguire tali operazioni in loco, o "in-place", implicherebbe il dover spostare ogni volta parte della sotto-sequenza considerata per fare spazio al valore minimo (un funzionamento simile a quello dell'[[IAA_06 - Algoritmi di ordinamento#Insertion Sort|Insertion Sort]]), e ciò vorrebbe dire eseguire un'operazione di costo $\Theta(n)$ per ognuno degli $n$ elementi da riordinare, portando il costo della fusione ad aumentare da $\Theta(n)$ a $\Theta(n^{2})$. Dunque, al costo di mantenere contenuto il costo computazionale dell'algoritmo di Merge Sort, si preferisce utilizzare quantità relativamente elevate di memoria per ospitare i nuovi array che vengono creati ad ogni chiamata di `Fondi`.

Notiamo un'altra particolarità del Merge Sort, che riguarda proprio l'algoritmo di Insertion Sort a cui abbiamo rimandato poco fa: complice, per certi versi, la somiglianza tra i funzionamenti di `Fondi` e dell'Insertion Sort, e nonostante l'Insertion Sort abbia un costo computazionale maggiore ($O(n^{2})$) del Merge Sort, si può affermare che **per valori $n$ sufficientemente piccoli, è più conveniente utilizzare l'Insertion Sort all'interno del Merge Sort**. Ipotizziamo, dunque, di avere il seguente algoritmo chiamato **`Merge_Insertion`**, un ibrido tra i due algoritmi che stiamo considerando, e chiamiamo $k$ il limite superato il quale torna a convenire il Merge Sort, dunque il limite che stabilisce se continuare con la solita catena di ricorsione prevista dall'algoritmo originale o se passare all'utilizzo dell'Insertion Sort:

```
def Merge_Insertion(A, k, primo, ultimo, dim):
	if (dim > k):
		medio = (primo + ultimo) // 2
		Merge_Insertion(A, k, primo, medio, medio - primo + 1)
		Merge_Insertion(A, k, medio + 1, ultimo, ultimo - primo)
		Fondi(primo, medio, ultimo)
	else:
		Insertion_Sort(primo, ultimo)
```

L'equazione di ricorrenza di questa nuova variante dell'algoritmo è la seguente:
$$\begin{cases} T(k)=\Theta(k^{2})\\T(n)=2T\left( \frac{n}{2} \right)+\Theta(n) \end{cases}$$
dove il caso base coincide con la chiamata all'algoritmo di Insertion Sort, che avviene quando $n\le k$. Ma quali valori può assumere $k$ affinché l'algoritmo `Merge_Insertion` mantenga lo stesso tempo di esecuzione del Merge Sort, e sia dunque potenzialmente preferibile ad esso? Per rispondere a questa domanda, risolviamo l'equazione di ricorrenza attraverso il [[IAA_05 - Ricorsione#Metodo iterativo|metodo iterativo]], ottenendo:
$$\begin{align}T(n)\,&=\,2T\left( \frac{n}{2} \right)+\Theta(n)\\&=\,2\left[ 2T\left( \frac{n}{4} \right)+\Theta\left( \frac{n}{2} \right) \right]+\Theta(n)\\&\dots\\&=\,2^{h}\, T\left( \frac{n}{2^{h}} \right)+\sum_{i\,=\,0}^{h\,-\,1}2^{i}\cdot \Theta\left( \frac{n}{2^{i}} \right)\\&=\,2^{h}\,T\left( \frac{n}{2^{h}} \right)+\sum_{i\,=\,0}^{h\,-\,1}\Theta(n)\end{align}$$
Ora, sappiamo che la catena di chiamate ricorsive procede finché $\frac{n}{2^{h}}=k$, da cui possiamo ottenere:
$$\frac{n}{2^{h}}=k\,\,\,\Rightarrow\,\,\,2^{h}=\frac{n}{k}\,\,\,\Rightarrow\,\,\,h=\log\left( \frac{n}{k} \right)$$
Sostituendo $h$ all'interno dell'equazione ottenuta, abbiamo:
$$\begin{align} T(n)\,&=\,2^{h}\,T\left( \frac{n}{2^{h}} \right)+\sum_{i\,=\,0}^{h\,-\,1}\Theta(n)\\&=\,2^{\log\left( \frac{n}{k} \right)}\cdot \Theta(k^{2})+\sum_{i\,=\,0}^{\log\left( \frac{n}{k} \right)\,-\,1}\Theta(n)\\&=\,\frac{n}{k}\,\Theta(k^{2})+\Theta\left( n\log\left( \frac{n}{k} \right) \right)\\&=\,\Theta(nk)+\Theta(n\,\log n)-\Theta(n\,\log k) \end{align}$$
Ponendo $k=O(\log n)$, il che vuol dire che deve valere la disuguaglianza $k\le c\cdot \log n$, otteniamo che:
$$T(n)=\Theta(n\,\log n)+\Theta(n\,\log n)-\Theta(n\,\log(\log n))=\Theta(n\,\log n)$$
Concludiamo, così, che se per valori $k\le c\cdot \log n$ viene utilizzato l'Insertion Sort internamente al Merge Sort, si ottiene **un costo computazionale invariato ma una riduzione notevole di costo in termini di memoria**, dato che l'Insertion Sort è un algoritmo che lavora in-place.

Una piccola curiosità: in Python, il comando `sort`, che può essere utilizzato per ordinare un oggetto di tipo `list`, viene implementato utilizzando la variante del Merge Sort integrata con l'Insertion Sort (variante che viene anche detta "**Timsort**"), e pertanto ha costo computazionale pari a $\Theta(n\,\log n)$.

Infine, per chiudere il paragrafo del Merge Sort, ne forniamo anche una **versione iterativa**: infatti, non solo il sotto-algoritmo `Fondi` è già iterativo, ma è possibile riformulare il corpo principale del Merge Sort rendendolo un algoritmo iterativo. Di seguito, si fornisce lo **pseudocodice della versione iterativa di Merge Sort**:

```
def Merge_Sort_Iterativo(A):
	l = 1
	
	while (l <= len(A) // 2):
		i = 0
		
		while (i <= len(A) - 2 * l):
			Fondi(A, i, i + l, i + 2 * l - 1)
			i += 2 * l
			
		l *= 2
```

[versione iterativa del Merge Sort: 09, slide 1 - 2]
___
##### Quick Sort

L'algoritmo **Quick Sort**, o di "**ordinamento veloce**", ha una caratteristica peculiare: nonostante abbia un **costo nel caso peggiore in $O(n^{2})$**, nel concreto per grandi valori di $n$ si rivela una soluzione vantaggiosa per alcuni fattori:
- ha un **tempo di esecuzione atteso di $\Theta(n\,\log n)$**;
- i **fattori costanti** inclusi nel suo costo sono **molto piccoli**;
- permette un **ordinamento in-place**.

Per certi versi, dunque, possiamo vedere il Quick Sort come un'unione dei vantaggi del [[IAA_06 - Algoritmi di ordinamento#Selection Sort|Selection Sort]] (principalmente l'ordinamento in-place) e del [[IAA_06 - Algoritmi di ordinamento#Merge Sort|Merge Sort]] (principalmente il ridotto tempo di esecuzione). Anche il Quick Sort, come il Merge Sort, sfrutta la strategia algoritmica del "**divide et impera**", che in questo caso può convenientemente essere espressa ricorsivamente tramite i seguenti punti:
- il passaggio del "**divide**" avviene selezionando, tra gli $n$ elementi considerati, un singolo elemento detto "pivot" (spesso viene selezionato come pivot il primo elemento, l'ultimo o quello centrale); la sequenza di elementi viene quindi divisa in due sotto-sequenze, la prima contenente tutti gli elementi minori del pivot, la seconda contenente quelli maggiori o uguali al pivot;
- il passaggio di "**impera**" avviene ordinando le due sotto-sequenze applicando ricorsivamente l'algoritmo su di esse, fino ad incontrare il caso base, che corrisponde a quando la sotto-sequenza considerata contiene un solo elemento, e dunque è sostanzialmente già ordinata.

Seppur il funzionamento dell'algoritmo risulti molto simile a quello del Merge Sort, la principale differenza sta nel quando vengono ordinate le sotto-sequenze: infatti, se nel Merge Sort l'ordinamento avviene alla fine, durante la ricomposizione delle varie sotto-sequenze, **nel Quick Sort l'ordinamento avviene gradualmente durante le divisioni ricorsive della sequenza iniziale**, dato che da subito le sotto-sequenze risultanti contengono una gli elementi minori del pivot e l'altra quelli maggiori. Per comodità, chiameremo la fase di divisione ricorsiva della sequenza di elementi "**partizionamento**".

Di seguito, lo **pseudocodice** dell'algoritmo di Quick Sort:

```
def Quick_Sort(A, ind_primo = 0, ind_ultimo = len(A) - 1):
	if (ind_primo < ind_ultimo):
		ind_medio = Partiziona(A, ind_primo, ind_ultimo)
		Quick_Sort(A, ind_primo, ind_medio)
		Quick_Sort(A, ind_medio + 1, ind_ultimo)
```

Per comprendere al meglio come funziona l'algoritmo, bisogna comprendere il funzionamento del sotto-algoritmo **`Partiziona`**, che si occupa proprio del partizionamento e che svolge gran parte del lavoro. Vediamo, quindi, lo **pseudocodice** di `Partiziona`:

```
def Partiziona(A, ind_primo, ind_ultimo):
	i, j = ind_primo - 1, ind_ultimo + 1
	pivot = A[ind_primo]
	
	while True:
		i += 1
		while A[i] < pivot:
			i += 1
		
		j -= 1
		while A[j] > pivot:
			j -= 1
		
		if i < j:
			A[i], A[j] = A[j], A[i]
		else:
			return j
```

Analizziamo, più nel dettaglio, il funzionamento di questo sotto-algoritmo. In questa implementazione, **il `pivot` è il primo elemento della sequenza considerata $A$**; oltre al `pivot`, inizializziamo anche due variabili **`i`** e **`j`**, che verranno utilizzati come **due puntatori** e di cui, in particolare, il primo opererà sulla parte sinistra della sequenza, per cui naturalmente il secondo opererà sulla parte destra. Entriamo, a questo punto, dentro il primo ciclo `while`, che ne contiene altri due al suo interno: il primo ciclo annidato lavora sul puntatore **`i`**, che **viene spostato verso destra** finché non viene trovato un valore `A[i]` minore del `pivot`; analogamente, nel secondo ciclo annidato, il puntatore **`j` viene spostato verso sinistra** finché non viene trovato un valore `A[j]` maggiore del `pivot`. Se `i` e `j` non si sono ancora incrociati, i due valori trovati sono "fuori posto", dato che `A[i]`, essendo minore del pivot, dovrebbe trovarsi nella parte sinistra della sequenza, mentre il valore `A[j]` dovrebbe trovarsi nella parte destra: dunque, in questo caso, **i due valori vengono scambiati** di posto. Questa catena di operazioni viene ripetuta **fino alla prima volta in cui `i` e `j` si incrociano**, poiché ciò implica che l'intera sequenza è stata esplorata senza trovare valori da scambiare; a questo punto, non rimane che **restituire `j`**, che fungerà da `ind_medio` nel corpo dell'algoritmo principale.

In seguito alla restituzione di `ind_medio` da parte di `Partiziona`, si avrà necessariamente che tutti i valori prima di `ind_medio` sono minori di quelli dopo di esso, dunque si potrà procedere con le chiamate ricorsive del Quick Sort sulle due sotto-sequenze generate, per ordinare anch'esse.

Ora, per comprendere meglio il funzionamento del Quick Sort, applichiamolo a un **esempio**. Supponiamo di avere il seguente array $A$:
$$[4,\,8,\,7,\,1,\,3,\,5,\,6,\,2]$$
Prendiamo il primo elemento dell'array, ossia $4$, come pivot e applichiamo il sotto-algoritmo `Partiziona`: vengono effettuati tre scambi durante la sua esecuzione, in ordine $2\,-\,4$, $3\,-\,8$ e $1\,-\,7$, portando l'array ad assumere la seguente forma:
$$[2,\,3,\,1,\,7,\,8,\,5,\,6,\,4]$$
L'`ind_medio` restituito sarà $2$, infatti possiamo osservare che tutti gli elementi contenuti nelle prime 3 posizioni di $A$ sono minori del pivot $4$, mentre tutti gli elementi contenuti nelle altre posizioni a destra sono maggiori o uguali dello stesso. In seguito, lo stesso algoritmo verrà applicato ricorsivamente sui due sotto-array $[2,\,3,\,1]$ e $[7,\,8,\,5,\,6,\,4]$, e così via al loro interno, fino ad arrivare all'array ordinato:
$$[1,\,2,\,3,\,4,\,5,\,6,\,7,\,8]$$

Vediamo, a questo punto, di calcolare il **[[IAA_03 - Costo computazionale|costo computazionale]]** dell'algoritmo di Quick Sort, partendo da quello del sotto-algoritmo `Partiziona`. Le prime istruzioni, banalmente, sono istruzioni elementari di costo $\Theta(1)$. La parte interessante arriva con il ciclo `while` più esterno, il cui costo è strettamente dipendente da ciò che avviene al suo interno (dato che la sua condizione, in realtà, imposta un ciclo infinito): i due cicli `while` annidati spostano i loro puntatori sempre e solo in un verso (`i` si sposta sempre verso destra, `j` si sposta sempre verso sinistra) e l'esecuzione si interrompe quando essi si incontrano o si oltrepassano, il che vuol dire che se `i` ha compiuto un numero $k$ di "passi", `j` deve necessariamente averne compiuti $n-k$. Sommando questi due valori abbiamo che, al termine dell'esecuzione di `Partiziona`, i due cicli annidati hanno compiuto complessivamente $k+(n-k)=n$ iterazioni, ed essendo ogni iterazione composta da un'istruzione elementare, il costo complessivo del ciclo diventa $n\cdot \Theta(1)=\Theta(n)$, il che ci porta ad affermare che **il costo computazionale di `Partiziona` è pari a $\Theta(n)$**. Ora, tornando all'algoritmo principale, notiamo che `Partiziona` suddivide l'array originale in due sotto-array, uno contenente $k$ elementi e l'altro contenente $n-k$ elementi, e applica ricorsivamente lo stesso algoritmo su questi due sotto-array, per cui è possibile stilare la seguente [[IAA_05 - Ricorsione#Equazioni di ricorrenza|equazione di ricorrenza]]:
$$\begin{cases} T(1) = \Theta(1) \\T(n)=\Theta(n) + T(k) + T(n-k)\end{cases}$$
Risolvere quest'equazione di ricorrenza risulta abbastanza infattibile con quasi tutti i metodi che conosciamo, tranne quello di **[[IAA_05 - Ricorsione#Metodo di sostituzione|sostituzione]]**, per cui è necessario ipotizzare una soluzione valida. Per farci un'idea, possiamo analizzare il caso migliore e il caso peggiore. Partiamo dal **caso migliore**, che corrisponde al caso in cui, ad ogni ricorsione, ogni sotto-array viene diviso in due metà simmetriche (ciò permette di dividere il "lavoro" equamente tra le due chiamate ricorsive, aumentando l'efficienza), caso in cui si ha $k=n-k=\frac{n}{2}$, e dunque:
$$\begin{cases} T(1)=\Theta(1) \\ T(n) = \Theta(n)+2T\left( \frac{n}{2} \right) \end{cases}$$
Quest'equazione di ricorrenza, di facile risoluzione e analoga a quella trovata per il [[IAA_06 - Algoritmi di ordinamento#Merge Sort|Merge Sort]], ha come soluzione **$T(n)=\Theta(n\,\log n)$**. Passiamo, ora, al **caso peggiore**, che corrisponde al caso in cui, ad ogni ricorsione, la dimensione di uno dei due sotto-array è 1 (ciò porta al maggiore squilibrio possibile tra le due chiamate ricorsive, diminuendo l'efficienza), caso in cui si ha $k=1$, e dunque:
$$\begin{cases} T(1)=\Theta(1) \\ T(n)=\Theta(n)+T(n-1) \end{cases}$$
Anche in questo caso, l'equazione risultante è facilmente risolvibile, ad esempio utilizzando il [[IAA_05 - Ricorsione#Metodo iterativo|metodo iterativo]], e la soluzione è $T(n)=\Theta(n^{2})$.

Notiamo che il costo computazionale del caso migliore è diverso da quello del caso peggiore, il che non ci permette ancora di fare una stima accurata; a questo punto, ci è utile pensare al **caso medio**, ossia quello in cui è equiprobabile, con probabilità $\frac{1}{n-1}$, che il pivot divida l'array da ordinare in due sotto-array di dimensioni $k$ e $n-k$, per tutti i valori di $k$ compresi tra $1$ e $n-1$. In questo caso, l'equazione di ricorrenza diventa:
$$\begin{cases} T(1)=\Theta(1) \\ T(n)= \Theta(n)+ \frac{1}{n-1}\cdot\sum_{k\,=\,1}^{n\,-\,1}(T(k)+T(n-k)) \end{cases}$$
Ora, per semplificarci un po' i calcoli, notiamo che per ogni valore $k$ da $1$ a $n-1$ il termine $T(k)$ compare in realtà due volte, dato che la sequenza di valori $k$ coincide in realtà con la sequenza di valori $n-k$, solo in ordine inverso; perciò, possiamo riscrivere la sommatoria ottenuta come:
$$\begin{cases} T(1)=\Theta(1) \\ T(n)=\Theta(n)+ \frac{2}{n-1}\cdot \sum_{q\,=\,1}^{n\,-\,1}\,T(q) \end{cases}$$
Proviamo a risolvere questa nuova equazione di ricorrenza con il **metodo di sostituzione**. Prima di tutto, **eliminiamo le notazioni asintotiche**:
$$\begin{cases} T(1)=k \\ T(n)= hn+ \frac{2}{n-1}\cdot\sum_{q\,=\,1}^{n\,-\,1}\,T(q) \end{cases}$$
A questo punto, ipotizziamo la soluzione $T(n)=O(n\,\log n)$, ossia che $T(n)\le an\,\log n$ per un qualche valore $a$. Procediamo verificando la soluzione nel **caso base**, ossia $T(2) = 2h + \frac{2}{2-1}\cdot T(1)=2h+2k$ (non usiamo $T(1)$ perché $\log \,1=0$, il che invaliderebbe il nostro procedimento, ma non ci sono sostanziali differenze), e otteniamo:
$$T(2)\,\le\,2a\,\log(2)\,\,\,\Rightarrow\,\,\,2h+2k\,\le \,2a\,\,\,\Rightarrow\,\,\,a\,\ge h+k$$
Dunque, per $a$ sufficientemente grande, il caso base è verificato. Passando al **passo induttivo**, 

[SLIDES: pag. 10/12]
[DISPENSE: pag. 25/27]
[EXYSS: pag. 82]

Dunque, per input di grandi dimensioni, generalmente **il Quick Sort è la scelta preferibile per l'ordinamento**, sia per il suo costo ridotto nella maggioranza dei casi e sia perché, a differenza del Merge Sort, esso esegue l'ordinamento in loco, senza bisogno di altro spazio d'appoggio. **Questo vantaggio**, però, **decade in certe situazioni**, ad esempio **quando i valori in input sono "poco disordinati"**, dato che per la natura dell'algoritmo ciò porterebbe a una serie di chiamate ricorsive molto inefficiente (se la sequenza da ordinare è poco disordinata, con tutta probabilità il pivot sarà il minimo o uno dei minimi, e ciò porterà a una suddivisione in sotto-sequenze sbilanciata); difatti, estremizzando questa ipotesi, il caso peggiore di esecuzione del Quick Sort corrisponde proprio a quello in cui la sequenza $A$ parte già come ordinata, risultando in un costo pari a $\Theta(n^{2})$. Per ovviare a tale inconveniente, si possono adottare alcune tecniche per **"randomizzare" la sequenza di valori da ordinare**, in modo da assicurare, o perlomeno rendere molto più probabile, un'esecuzione che ricada nel caso medio. Tra queste, le tecniche più comuni sono:
- **permutare casualmente i valori della sequenza**;
- **scegliere il pivot casualmente**, piuttosto che scegliere a priori il valore più a sinistra o più a destra.
___
##### Heap Sort

L'algoritmo **Heap Sort**, seppur piuttosto complesso, presenta ottime caratteristiche e prestazioni: come il [[IAA_06 - Algoritmi di ordinamento#Merge Sort|Merge Sort]], presenta un **costo computazionale in $O(n\,\log n)$ anche nel caso peggiore**, mentre come gli [[IAA_06 - Algoritmi di ordinamento#Algoritmi di ordinamento naif|algoritmi di ordinamento naif]] permette di **ordinare in loco**. 

Il funzionamento di questo algoritmo si basa su una particolare organizzazione dei dati, ossia una "**[[IAA_07 - Strutture dati|struttura dati]]**" (argomento che approfondiremo in seguito) detta "**heap**". Possiamo vedere un heap come un **[[IAA_07 - Strutture dati#Alberi binari|albero binario]] completo o quasi completo**, in ci **tutti i livelli eccetto l'ultimo sono pieni** e in cui **i nodi sono addensati a sinistra**. Di seguito, un esempio di heap:

![[heap_esempio.png]]

Come si può facilmente notare dall'immagine, gli heap presentano anche un'altra proprietà fondamentale: **la chiave di ogni nodo** (ossia il valore contenuto al suo interno) **è sempre maggiore o uguale delle chiavi contenute nei suoi figli**, proprietà che possiamo indicare con il nome di "**proprietà di ordinamento verticale**".

Nonostante la struttura ad albero, il modo forse più facile e comune per implementare un heap del genere è tramite un **array**, i cui indici andranno da $0$ fino al numero di nodi dell'heap, ossia il cosiddetto "**Heap Size**", decrementato di $1$. Va da sé, però, che per poter considerare tale array un'implementazione efficace dell'heap esso dovrà rispettare alcune caratteristiche:
- l'array dovrà essere **riempito da sinistra verso destra**, e se ha dimensione maggiore dell'Heap Size allora gli elementi aventi indice maggiore o uguale a quest'ultimo non faranno parte dell'heap;
- **ogni nodo dell'heap corrisponde a uno e un solo elemento dell'array**;
- la **radice dell'albero** corrisponde a **`A[0]`** e rappresenta il **valore massimo dell'heap**, per cui l'ottenimento del massimo valore memorizzato in un heap ha costo pari a $\Theta(1)$;
- considerato il **nodo generico `A[i]`**, il suo **figlio sinistro** (se esiste) corrisponde all'elemento **`A[2i + 1]`** mentre il suo **figlio destro** (se esiste) corrisponde all'elemento **`A[2i + 2]`**;
- di conseguenza, considerato sempre un nodo generico `A[i]`, suo **padre** corrisponderà all'elemento **`A[(i - 1) / 2]`**.

Di seguito, un array che corrisponde a un'implementazione dell'heap mostrato in precedenza:

![[heap_esempio1.png]]

e, per visualizzare meglio il passaggio tra modello teorico e modello pratico, si ripropongono questi ultimi in coppia, evidenziando l'ordine di inserimento dei nodi dell'albero all'interno dell'array:

![[heap_esempio2.png]]

Si può pensare sostanzialmente, che **scorrere l'array da sinistra verso destra equivale a muoversi lungo l'albero per livelli**, dall'alto verso il basso e da sinistra verso destra. Viceversa, scorrere l'array da destra verso sinistra equivale a muoversi al contrario lungo l'albero, dunque dal basso verso l'alto e da destra verso sinistra.

Dato che l'heap ha tutti i livelli completamente pieni tranne, eventualmente, l'ultimo, si può affermare che **l'altezza $h$ di un heap è in $\Theta(\log n)$**, dove con $n$ si indica il numero di nodi dell'heap stesso. Inoltre, nell'implementazione tramite array, la proprietà di ordinamento verticale indica che **tutti gli elementi in posizione `i`**, ad eccezione della radice, **sono minori o uguali degli elementi in posizione `(i - 1) / 2`**. 

L'heap viene utilizzato soprattutto per eseguire in modo efficiente operazioni di **estrazione del massimo**, di **inserimento** e di **cancellazione** di elementi. Nella seguente tabella, per dimostrare ciò, facciamo un confronto tra le prestazioni dell'heap e quelle di un semplice array, prima non ordinato e poi ordinato:

| Struttura dati     | Estrazione del massimo | Inserimento | Cancellazione |
| ------------------ | ---------------------- | ----------- | ------------- |
| Array non ordinato | $\Theta(n)$            | $\Theta(1)$ | $\Theta(1)$   |
| Array ordinato     | $\Theta(1)$            | $O(n)$      | $O(n)$        |
| Heap               | $O(\log n)$            | $O(\log n)$ | $O(\log n)$   |

Come si può notare, gli array in certe condizioni potrebbero essere leggermente più efficienti in alcune operazioni, ma sarebbero molto meno efficienti in altre, mentre il costo $O(\log n)$ dell'heap non solo rimane "costante", ma è anche relativamente basso.

A questo punto, avendo chiarito funzionamento e implementazione dell'heap, siamo pronti a parlare più concretamente dell'algoritmo Heap Sort. Per poter applicare tale algoritmo su un array $A$, è necessario prima di tutto **modificare $A$ tramite due funzioni ausiliarie**:
- **`Heapify`**, che permette di **ripristinare le proprietà di un heap**, posto che i due sotto-alberi della radice siano a loro volta due heap, in un tempo $O(\log n)$;
- **`Build_Heap`**, che **trasforma un array disordinato in un heap** sfruttando la funzione **`Heapify`**, in un tempo $\Theta(n)$.

Vediamo più nel dettaglio ciascuna di queste funzioni ausiliarie, partendo da **`Heapify`**. Come accennato prima, tale funzione permette di **mantenere o ripristinare le proprietà di un heap**, e in particolare quella di **ordinamento verticale**, partendo però dal presupposto che tali proprietà vengano invece rispettate dai due sotto-alberi della radice dell'albero considerato: ciò implica che **l'unico nodo che può violare la proprietà di ordinamento verticale è la radice stessa**, che potrebbe eventualmente essere minore di uno o di entrambi i figli. Se ciò si verifica, la funzione farà i seguenti passaggi:
- **scambia la radice con il maggiore dei suoi due figli**;
- **verifica che il sotto-albero coinvolto nello scambio mantenga le proprietà di un heap**, riapplicandosi [[IAA_05 - Ricorsione#Cos'è un algoritmo ricorsivo?|ricorsivamente]] su tale sotto-albero.

Di seguito, un esempio di applicazione di quanto detto finora:

![[heapify_esempio.png]]

Dunque, in parole povere, `Heapify` va a spostare il valore della radice lungo un opportuno cammino verso il basso finché tutti i sotto-alberi le cui radici si trovano lungo quel cammino risultano rispettare le proprietà di un heap. Di seguito, vediamo lo **pseudocodice** della funzione `Heapify`:

```
def Heapify(A, i, heap_size):
	l = A[2i + 1]
	r = A[2i + 2]
	indice_max = i
	
	if l < heap_size and A[l] > A[i]:
		indice_max = l
	if r <= heap_size and A[r] > A[indice_max]:
		indice_max = r
		
	if indice_max != i:
		A[i], A[indice_max] = A[indice_max], A[i]
		Heapify(A, indice_max, heap_size)
```

Ora, troviamo il **[[IAA_03 - Costo computazionale|costo computazionale]]** della funzione `Heapify`. Come si può facilmente notare, tutte le operazioni eseguite dalla funzione, ad eccezione della chiamata ricorsiva, sono istruzioni elementari di costo $\Theta(1)$

[SLIDES: pag. 9]
[DISPENSE: pag. 32]
[EXYSS: pag. 86 - 87]

Passiamo, ora, alla funzione **`Build_Heap`**. Come accennato in precedenza, essa si occupa di 

[SLIDES: pag. 10/16]
[DISPENSE: pag. 32/35]
[EXYSS: pag. 87/89]
___
## Algoritmi di ordinamento lineari

[[IAA_06 - Algoritmi di ordinamento#Complessità minima di un ordinamento|Qualche paragrafo fa]], abbiamo dimostrato che la complessità minima di un algoritmo di ordinamento basato su confronti è $\Omega(n\,\log n)$. Ciononostante, è possibile trovare degli algoritmi di ordinamento di costo inferiore, a patto che essi non si basino sul confronto degli $n$ elementi da ordinare. In particolare, in questo paragrafo andremo ad approfondire due **algoritmi di ordinamento aventi costo computazionale lineare** (non sempre, ma nel caso medio sì), ossia:
- il **[[IAA_06 - Algoritmi di ordinamento#Counting Sort|Counting Sort]]**;
- il **[[IAA_06 - Algoritmi di ordinamento#Bucket Sort|Bucket Sort]]**.

##### Counting Sort

L'algoritmo di **Counting Sort** si basa sull'ipotesi che **ciascuno degli $n$ elementi da ordinare è un intero compreso in un intervallo $[0,\,k]$**. L'idea è quella di fare in modo che **il valore di ogni elemento determini direttamente la sua posizione nella sequenza ordinata**, senza dunque il bisogno di confrontarlo con altri elementi per trovarla: per fare ciò, si crea un array di supporto di lunghezza $k+1$, dove ogni posizione $i$ dell'array conterrà il numero di occorrenze del valore $i$ all'interno dell'array iniziale; sfruttando, poi, questo array di appoggio, sarà possibile riscrivere l'array iniziale, risultando nella sua versione ordinata.

Per comprendere meglio il funzionamento dell'algoritmo, vediamo un esempio concreto, considerando il seguente array $A$:
$$[0,\,6,\,7,\,2,\,5,\,6,\,1,\,0,\,4,\,4,\,1,\,6]$$
Abbiamo che $k=7$, dato che tutti i valori contenuti nell'array $A$ sono inclusi nell'intervallo $[0,\,7]$. Si hanno, inoltre, $n=12$ elementi all'interno di $A$. Creiamo, dunque, un array di appoggio $C$ di lunghezza $k+1=8$, inizialmente contenente $0$ in tutte le sue posizioni, e scorrendo $A$ andiamo a conteggiare il numero di occorrenze di ciascun valore, andando ad incrementare di $1$ il valore $C[i]$ nel momento in cui si trova il valore $i$ in $A$. Così facendo, $C$ assumerà la seguente forma:
$$[2,\,2,\,1,\,0,\,2,\,1,\,3,\,1]$$
dato che $0$ compare 2 volte nell'array iniziale, $1$ compare anch'esso 2 volte, $2$ compare una sola volta, e così via. Si noti che, per natura dell'algoritmo, vale la seguente equivalenza:
$$\sum_{i\,=\,0}^{k}C[i]=n$$
A questo punto, scorrendo $C$, andremo a sovrascrivere i valori di $A$, ricopiando in esso ciascun indice di $C$ tante volte quanto è il valore di $C$ in tale posizione (dunque, nelle prime due posizioni di $A$ inseriremo due $0$, nelle seguenti due inseriremo due $1$, e così via), portando l'array $A$ a diventare il seguente array ordinato:
$$[0,\,0,\,1,\,1,\,2,\,4,\,4,\,5,\,6,\,6,\,6,\,7]$$

Di seguito, lo **pseudocodice** dell'algoritmo di Counting Sort:

```
def Counting_Sort(A):
	k = max(A)
	n = len(A)
	
	C = [0] * (k + 1)            # creazione di un array C di lunghezza k + 1
	
	for j in range(n):
		C[A[j]] += 1
	
	j = 0
	for i in range(k):
		while C[i] > 0:
			A[j] = i
			j += 1
			C[i] -= 1
```

Analizziamo l'algoritmo più nel dettaglio: la prima istruzione si occupa di trovare il massimo dell'array $A$ (essendo l'array non ordinato, tale operazione richiederà di scorrere tutto l'array, e avrà dunque costo pari a $\Theta(n)$) e memorizzarlo nella variabile `k`; in seguito, dopo aver memorizzato in `n` il numero di elementi di $A$, si va a creare l'array di appoggio $C$, di lunghezza $k + 1$ e con tutti i suoi elementi inizializzati a $0$ (tale operazione avrà costo pari a $\Theta(k)$); entriamo, ora, nel primo ciclo `for` dell'algoritmo, che effettua $n$ iterazioni e che, per ogni elemento contenuto in $A$, va ad incrementare il valore contenuto in $C$ all'indice pari all'elemento di $A$ considerato (in seguito a questo ciclo, dunque, l'array $C$ conterrà il numero di occorrenze di ciascuno dei suoi indici in $A$); a questo punto entreremo nel secondo ciclo `for`, che andrà a scandire l'array $C$ e, per ogni valore $C[i]$, andrà sostanzialmente a scrivere $C[i]$ copie di $i$ nell'array $A$, andando ovviamente in ordine crescente di indici (è qui che avviene l'ordinamento vero e proprio).

Per quanto riguarda il **costo computazionale** dell'algoritmo, esso è pari a:
$$T(n)\,=\,\Theta(n)+\Theta(1)+\Theta(k)+\Theta(1)\cdot n+\Theta(1)\cdot \sum_{i\,=\,0}^{k}C[i]\,=\,\Theta(k)+\Theta(n)\,=\,\Theta(max(k,\,n))$$
Nel caso in cui $k=O(n)$, si ottiene che il costo complessivo $T(n)$ dell'algoritmo è pari a $\Theta(n)$, rendendolo in tali casi un algoritmo di ordinamento lineare. Infatti, il costo computazionale si divide sostanzialmente in due casi:
- se $k\le n$, allora $T(n)=\Theta(n)$;
- se $k>n$, allora $T(n)=\Theta(k)$.

Questa versione del Counting Sort, seppur perfettamente funzionante con numeri interi inclusi nell'intervallo $[0,\,k]$, non è adeguata in presenza di "**dati satellite**", ossia di ulteriori dati collegati a ciascun elemento da ordinare. In tal caso, si dovrà ricorrere a una soluzione un po' più complessa, nella quale, oltre all'array $A$ che contiene gli $n$ elementi da ordinare, sono necessarie altre due strutture d'appoggio:
- un array ausiliario $B$ di $n$ elementi, che alla fine conterrà la sequenza ordinata;
- un array ausiliario $C$, contenente $k$ elementi, per effettuare i conteggi.

Vediamo lo **pseudocodice** di questa nuova versione di Counting Sort:

```
def Counting_Sort_con_datisatellite(A):
	k = max(A)
	n = len(A)
	
	C = [0] * (k + 1)
	B = [0] * n
	
	for j in range(n):
		C[A[j]] += 1
		
	for i in range(1, k):
		C[i] += C[i - 1]
		
	for j in range(n, -1, -1):
		B[C[A[j]]] = A[j]
		C[A[j]] -= 1
		
	return B
```

Analizziamo più nel dettaglio il funzionamento dell'algoritmo: anche in questo caso, memorizziamo in `k` e in `n` rispettivamente il massimo e la lunghezza di $A$; passiamo, a questo punto, a inizializzare i due array $C$ e $B$, il primo contenente $k+1$ elementi e il secondo contenente $n$ elementi (dato che sarà proprio quest'ultimo a contenere la sequenza ordinata); entriamo, ora, nel primo ciclo `for`, che effettua il conteggio nell'array $C$ come nella versione originale del Counting Sort; a questo punto, entriamo nel secondo ciclo `for` e andiamo a scorrere l'array $C$ una seconda volta (partendo dal secondo elemento), sommando a ogni elemento $C[i]$ l'elemento precedente $C[i - 1]$, e al termine di tale ciclo avremo che $C[i]$ conterrà quella che sarà l'ultima posizione, nel vettore ordinato, di un elemento di valore $i$, mentre la differenza $C[i]-C[i-1]$ corrisponderà al numero di elementi aventi valore pari a $i$; a questo punto, si entra nel terzo e ultimo ciclo `for`, che scorre l'array $A$ da destra verso sinistra, 

[SLIDES: pag. 4 - 5]
[DISPENSE: pag. 38 - 39]
[EXYSS: pag. 92]
___
##### Bucket Sort

L'algoritmo di **Bucket Sort**, similmente a quello di [[IAA_06 - Algoritmi di ordinamento#Counting Sort|Counting Sort]], necessita di una pre-condizione sui valori presi in input: si assume che **gli $n$ valori da ordinare siano equamente distribuiti in un intervallo $[1,\,k]$**.

[SLIDES: pag. 6 - 7]
[DISPENSE: pag. 39 - 40]
___