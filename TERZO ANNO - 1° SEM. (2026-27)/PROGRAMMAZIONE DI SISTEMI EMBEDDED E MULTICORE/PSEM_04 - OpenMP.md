Allo stesso modo di Pthreads, **OpenMP** è un'**API per la programmazione di sistemi [[PSEM_02 - Programmazione parallela|MIMD]] e shared-memory**, dunque in cui **ogni thread o processo può avere accesso a tutta la memoria disponibile**, e in cui **i vari core attivi lavorano autonomamente**.

Per utilizzare OpenMP all'interno di un programma C, si dovrà necessariamente **includere l'header file `omp.h`**.

## Differenze tra Pthreads e OpenMP

Nonostante sia Pthreads che OpenMP siano delle API per lo stesso tipo di programmazione parallela, tra le due ci sono alcune **differenze** fondamentali.

Innanzitutto, **Pthreads richiede che il programmatore specifichi in modo chiaro la mansione e il comportamento di ciascun thread** che viene lanciato; al contrario, **OpenMP**, spesso, **permette semplicemente di dichiarare che un blocco di codice debba essere eseguito "in parallelo"**, e la divisione del lavoro tra i threads sarà gestita automaticamente dal compilatore e dal sistema runtime. Da questa caratteristica, in realtà, deriva un'altra fondamentale differenza tra le due interfacce: Pthreads è una libreria che può essere semplicemente "linkata" a un qualsiasi programma C, e dunque **un programma con istruzioni Pthreads può essere compilato da qualsiasi compilatore C** (supponendo, ovviamente, che il sistema disponga della libreria Pthreads); al contrario, OpenMP richiede supporto specifico per alcune operazioni, dunque **è possibile che un determinato compilatore C non possa compilare programmi che utilizzano OpenMP**.

Si può intuire ancora un'altra differenza tra Pthreads e OpenMP, stavolta che riguarda il livello di astrazione: **Pthreads è un'API di più basso livello**, che ci permette di programmare virtualmente qualsiasi comportamento o divisione di lavoro che possiamo immaginare; invece, **OpenMP opera a un livello più alto**, delegando alcuni dettagli del comportamento dei threads al compilatore e al sistema runtime, semplificando di conseguenza il lavoro del programmatore, ma dandogli al tempo stesso minore libertà.
___
## Basi della programmazione in OpenMP

L'API fornita da OpenMP viene definita "**directives-based**", o "**basata su direttive**": ciò vuol dire che la specifica dei blocchi di codice da eseguire in parallelo viene eseguita grazie a **istruzioni speciali destinate al pre-processore**, chiamate "**pragmas**". Si tratta di direttive che possono essere aggiunte a un programma per permettere comportamenti non conformi all'implementazione "base" di C, e che vengono ignorate dai compilatori che non le supportano: ciò vuol dire che, se scritto accuratamente, un programma che utilizza OpenMP può in realtà essere compilato ed eseguito da qualsiasi compilatore C, al contrario di quanto detto [[PSEM_04 - OpenMP#Differenze tra Pthreads e OpenMP|in precedenza]].

In C e in C++, le pragmas cominciano sempre con:

```
#pragma
```

Come ogni direttiva destinata al pre-processore, **le pragmas sono sempre lunghe una riga**. Ciò che segue la keyword `pragma` dipende interamente dal contesto e dallo scopo della pragma in questione.

Per comprendere meglio come applicare quanto appena detto, vediamo un esempio semplice:

```
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

void Hello()
{
	int my_rank = omp_get_thread_num();
	int thread_count = omp_get_num_threads();
	
	printf("Hello from thread %d of %d!\n", my_rank, thread_count);
}

int main(int argc, char* argv[])
{
	int thread_count = strtol(argv[1], NULL, 10);
	
	#pragma omp parallel num_threads(thread_count)
	Hello();
	
	return 0;
}
```

Capiamo, innanzitutto, come **compilare ed eseguire un programma OpenMP**. La **compilazione** mediante **`gcc`** è in realtà molto semplice, similmente a [[PSEM_03 - MPI#Compilazione ed esecuzione|MPI]]: basterà infatti aggiungere l'**opzione `-fopenmp`** al comando regolare. Supponendo, dunque, che il nostro file di esempio visto poco fa si chiami `omp_hello.c`, e di volerlo compilare nell'eseguibile `omp_hello`, il comando necessario sarà:

```
gcc -g -Wall -fopenmp omp_hello.c -o omp_hello
```

Per **eseguire**, invece, il programma compilato, basterà **specificare il numero di threads** con cui eseguire le sezioni parallele del programma. Nel nostro caso, se volessimo ad esempio utilizzare 4 threads, scriveremo:

```
./omp_hello 4
```

Eseguire il programma `omp_hello` stamperà a schermo 4 messaggi di saluto, uno per ciascun thread. Attenzione, però: **non è garantito l'ordine in cui questi threads svolgeranno la loro mansione**; assicurare un determinato ordine di esecuzione è tuttavia possibile, e come farlo verrà approfondito [[TODO: in seguito]].

Approfondiamo, a questo punto, il codice effettivo. Chiariamo innanzitutto lo scopo della chiamata alla funzione **`strtol`**, la cui sinossi completa è:

```
long strtol(
	const char*   number_p,
	char**        end_p,
	int           base
);
```

Il primo parametro, **`number_p`**, è una stringa che, nel nostro caso, conterrà il primo parametro aggiuntivo del comando utilizzato per eseguire il programma; non utilizzeremo il secondo parametro, **`end_p`**, quindi nell'esempio gli verrà assegnato un valore `NULL`; il terzo e ultimo parametro, **`base`**, indica la base numerica in cui processare la stringa `number_p` (il valore di ritorno, infatti, sarà un dato di tipo `long`, dunque un numero), e nel nostro caso essa sarà la base 10. In parole povere, la funzione `strtol` viene utilizzata per capire, all'interno del programma, il numero di threads da utilizzare per le sezioni parallele dello stesso.

Arriviamo così alla parte interessante del programma, ossia la riga 17, in cui compare la direttiva:

```
#pragma omp parallel num_threads(thread_count)
```

Scomponiamo la pragma nelle sue componenti: innanzitutto, **tutte le pragmas relative a OpenMP presentano**, dopo `pragma`, **la keyword `omp`**; vediamo, in seguito, la parola **`parallel`**, che indica che **il blocco di codice successivo alla pragma dovrà essere eseguito in parallelo da più threads**. È chiara, a questo punto, una caratteristica fondamentale dei programmi OpenMP: essi sono **globalmente sequenziali**, ma **localmente paralleli**; in altre parole, un programma OpenMP viene eseguito generalmente in modo sequenziale, tranne per certe parti (specificate dal programmatore) in cui entrano in gioco i threads e che vengono eseguite in modo parallelo. Questo paradigma di esecuzione viene detto "**fork-join paradigm**". Nella sua forma più basilare, una pragma `parallel` in OpenMP è semplicemente:

```
#pragma omp parallel
```

Valutare la direttiva in questa forma **lascia decidere al sistema runtime quanti thread eseguiranno il blocco di codice successivo** (solitamente, verrà eseguito un thread per ogni core disponibile sul sistema in quel momento). Nella maggior parte dei casi, e anche nel nostro esempio, si va invece a **specificare il numero di threads che eseguiranno il blocco parallelo**, e per fare ciò utilizziamo una "**clausola**", ossia **`num_threads`**. Nel caso di `omp_hello`, il numero di threads specificato è `thread_count`, ossia il valore che forniamo da terminale al momento dell'esecuzione del programma. È importante ricordare che **possono esserci limitazioni di sistema al numero di threads che possono essere avviati da un processo**: lo standard OpenMP, infatti, non garantisce che verranno effettivamente avviati tanti threads quanti sono quelli specificati. Nella maggior parte dei sistemi moderni, è possibile avviare centinaia o migliaia di threads, dunque tipicamente non si incapperà in questo limite.

In termini tecnici, chiamiamo il gruppo di threads che sta eseguendo il blocco parallelo (che include sia il thread originale che i nuovi threads appena avviati) "**team**", al cui interno troviamo dunque il "**master**", ossia il thread di esecuzione originale, il "**parent**", ossia il thread che ha incontrato la pragma e ha avviato il team di threads (tipicamente, il parent coincide con il master), e i "**children**", ossia i vari threads avviati in concomitanza dell'esecuzione del blocco parallelo. Quando il parent incontra la pragma, dunque, vengono avviati `thread_count - 1` nuovi children, e il parent insieme a quest'ultimi procedono con l'esecuzione parallela del blocco di codice seguente. Al termine dell'esecuzione dello stesso, si incontra una **"barriera" implicita**, in modo che si attenda il completamento di tutti i children prima di restituire il controllo al parent e proseguire nell'esecuzione del programma.

Manca, ora, da approfondire il corpo della funzione `Hello()`, al cui interno troviamo due chiamate a funzioni specifiche di OpenMP:

```
int omp_get_thread_num();
int omp_get_num_threads();
```

Chiamare la prima restituisce il **rango o ID del thread chiamante** (anche in questo caso, i ranghi andranno da $0$ a `thread_count - 1`), mentre la seconda restituisce il **numero di threads contenuti nel team**. Tali informazioni vengono poi utilizzate per stampare il messaggio in modo accurato.

##### Controllo degli errori

Per rendere il programma `omp_hello.c` più semplice e leggibile, è stato omesso qualsiasi **controllo degli errori**. In generale, tuttavia, è opportuno provare ad anticipare possibili errori e prevenirli, come si farebbe con un qualsiasi programma.

Nel nostro caso, e analogamente in buona parte dei possibili programmi OpenMP, alcuni controlli che converrebbe fare sono ad esempio:
- verificare l'effettiva presenza di un parametro inserito da linea di comando;
- controllare il valore del parametro inserito, assicurandoci che sia positivo (non si può avviare un numero negativo di threads);
- controllare che il numero di threads avviati dalla pragma `parallel` sia effettivamente pari a `thread_count - 1`.

Un'altra potenziale fonte di problemi è il compilatore: se il compilatore scelto per compilare il programma non supporta OpenMP, la pragma `parallel` verrà semplicemente ignorata, ma lo stesso non varrà per l'istruzione `#include <omp.h>` e per le chiamate alle funzioni `omp_get_thread_num` e `omp_get_num_threads`, che genereranno errori. Per ovviare a questi problemi, possiamo **verificare se la macro `_OPENMP` del pre-processore è definita**, e effettuare l'inclusione e le chiamate solo in tal caso. Dunque, invece della semplice inclusione, scriveremo:

```
#ifdef _OPENMP
#include <omp.h>
#endif
```

Poi, invece delle semplici chiamate a funzione, scriveremo:

```
#ifdef _OPENMP
	int my_rank = omp_get_thread_num();
	int thread_count = omp_get_num_threads();
#else
	int my_rank = 0;
	int thread_count = 1;
#endif
```

In questo modo, nel caso in cui OpenMP non sia disponibile, il programma tratterà la funzione `Hello()` come una normale funzione single-threaded. 

[SLIDES: pag. 41- 42 - 47 - 52/54 - 57/60 - 109/111]
___
## Parallelizzare cicli `for` e sincronizzazione

Un'altra pragma molto utile e comune fornita da OpenMP è la **pragma `parallel for`**, utilizzata, come suggerisce il nome, per **parallelizzare i cicli `for`**.

[SLIDES: pag. 63/67 -  70/74 - 76/87 - 91/97 - 99/106 - 114/121 - 123/127]
[LIBRO: pag. 227/231 - 236/243]
___
## Dipendenze sui dati

[SLIDES: pag. 130/134 - 137/157 - 160 - 162]
[LIBRO: pag. ]
___