Come abbiamo anticipato [[PSEM_02 - Programmazione parallela|in precedenza]], i sistemi paralleli (in particolare, in questo capitolo, tratteremo dei MIMD) si possono dividere in sistemi "shared-memory" e "distributed-memory". Concentriamoci sui secondi: si tratta di sistemi in cui **ogni core ha associato ad esso una memoria "personale"**, a cui solo tale core può accedere, e **ciascuna delle coppie core-memoria è connessa a una rete**, in modo da permettere la comunicazione attraverso il **passaggio di messaggi**, o "**message-passing**". Nell'ambito dei programmi basati sul passaggio di messaggi, un **programma eseguito su una singola coppia core-memoria** viene comunemente detto "**processo**", e due processi potranno comunicare tra loro sostanzialmente chiamando delle specifiche funzioni: più nello specifico, un processo chiamerà una funzione di "**send**", o di invio, mentre l'altro chiamerà una funzione di "**receive**", o di ricezione. 

In questo capitolo, approfondiremo una particolare implementazione di questo modello di message-passing, ossia **MPI** (Message-Passing Interface). Si tratta in poche parole di una **libreria di funzioni**, che possono essere chiamate da un qualsiasi programma C o Fortran. Di queste funzioni, vedremo:
- le principali **funzioni di send** e **receive**;
- alcune "**comunicazioni collettive**", ossia funzioni globali che possono riguardare più di due processi contemporaneamente.

Per utilizzare le funzioni incluse in MPI, si dovrà includere l'header file **`mpi.h`** all'inizio del programma.

## Scrivere un programma parallelo con MPI

Per iniziare a prendere confidenza con MPI, partiamo da un classico programma "Hello, World!", come il seguente:

```
#include <stdio.h>

int main()
{
   printf("Hello, World!\n");
   return 0;
}
```

e vediamo come **parallelizzarlo utilizzando MPI**. L'idea è la seguente: piuttosto che far stampare un messaggio a ciascuno dei processi che creeremo, vogliamo che ogni processo mandi il suo messaggio a un processo "principale" e che la stampa di tutti i messaggi sia delegata a quest'ultimo. Per farlo, introduciamo un concetto fondamentale della programmazione parallela, i "**ranghi**": è una pratica standard identificare ogni processo con un intero non-negativo, in modo che $p$ processi abbiano ranghi $0$, $1$, $2$... fino a $p-1$; ciò torna utile per individuare i processi all'interno del programma e assegnare ad essi ruoli e mansioni diverse. Ad esempio, nel nostro esempio, faremo in modo che il processo "principale" sia il primo, ossia quello con rango $0$. Vediamo, dunque, un esempio di programma che consegua l'obiettivo:

```
#include <stdio.h>
#include <string.h>
#include <mpi.h>

const int MAX_STRING = 100;

int main()
{
   char greeting[MAX_STRING];
   int comm_sz;
   int my_rank;
   
   MPI_Init(NULL, NULL);
   MPI_Comm_size(MPI_COMM_WORLD, &comm_sz);
   MPI_Comm_rank(MPI_COMM_WORLD, &my_rank);
   
   if (my_rank != 0) {
      sprintf(greeting, "Greetings from process %d of %d!", my_rank, comm_sz);
      MPI_Send(greeting, strlen(greeting) + 1, MPI_CHAR, 0, 0, MPI_COMM_WORLD);
   } else {
      printf("Greetings from process %d of %d!\n", my_rank, comm_sz);
      for (int i = 1; i < comm_sz; i++)
      {
         MPI_Recv(greeting, MAX_STRING, MPI_CHAR, i, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
         printf("%s\n", greeting);
      }
   }
   
   MPI_Finalize();
   return 0;
}
```

Notiamo subito una particolarità delle funzioni incluse nella libreria MPI: **tutti gli identificatori di tali funzioni cominciano con `MPI_`**; inoltre, **la prima lettera che segue il trattino basso è quasi sempre maiuscola**, e lo stesso vale per tutte le lettere degli identificatori delle costanti.

##### Le prime funzioni MPI

Analizziamo, a questo punto, le principali funzioni di MPI che vengono utilizzate in questo programma, partendo da:

```
int MPI_Init(
   int*      argc_p,
   char***   argv_p);
```

**`MPI_Init`** è **la prima funzione MPI che va chiamata in un programma**, e provvede a preparare tutto il necessario per l'esecuzione parallela dello stesso (allocazione dei buffer per il message-passing, assegnazione dei ranghi ai vari processi, ecc. ecc.). I parametri che prende in input sono:
- **`int* argc_p`**, un puntatore all'argomento `argc` eventualmente dato in input al `main`;
- **`char*** argv_p`**, un puntatore all'argomento `argv` eventualmente dato in input al `main`.

Nel nostro esempio, il programma è molto semplice e non fa utilizzo di questi argomenti, dunque possiamo passare direttamente due valori `NULL`. Per quanto riguarda il **valore di ritorno**, come per la maggior parte delle funzioni MPI `MPI_Init` restituisce un **codice di errore** rappresentato da un numero intero, che può essere eventualmente controllato per avere un maggior controllo dell'esecuzione. L'altra funzione fondamentale di MPI, per certi versi speculare a `MPI_Init`, è:

```
int MPI_Finalize();
```

Si tratta dell'**ultima funzione MPI che viene chiamata in un programma**, e il suo scopo principale è di **liberare eventuali risorse allocate** e informare il sistema che la libreria MPI non sarà più necessaria. Sulla base di quanto detto finora su queste due funzioni, possiamo configurare una sorta di **modello generico di un programma MPI**, che tendenzialmente assumerà la seguente forma:

```
#include <mpi.h>

int main(int argc, char* argv[])
{
   ...

   /* Nessuna chiamata a funzioni MPI prima di questa riga */
   MPI_Init(&argc, &argv);
   
   ...
   
   MPI_Finalize();
   /* Nessuna chiamata a funzioni MPI dopo questa riga */
   
   return 0;
}
```

A questo punto, cerchiamo di capire anche cosa riguardano le funzioni **`MPI_Comm_size`** e **`MPI_Comm_rank`**. Per poterle analizzare, dobbiamo innanzitutto introdurre i cosiddetti "**communicators**": in MPI, un communicator è in parole povere una **collezione di processi che possono mandare messaggi tra di loro**. Del resto, uno degli scopi della chiamata a `MPI_Init` è proprio definire un communicator, in particolare un **communicator che conterrà tutti i processi creati dall'utente all'avvio del programma**: tale communicator prende il nome di **`MPI_COMM_WORLD`**. Le due funzioni di cui stiamo per parlare servono a **ottenere informazioni su un determinato communicator**, e nel nostro esempio quest'ultimo è proprio `MPI_COMM_WORLD`. La prima funzione che andiamo a vedere è:

```
int MPI_Comm_size(
   MPI_Comm   comm,
   int*       comm_sz_p);
```

Eseguire tale funzione va a **scrivere all'indirizzo `comm_sz_p` il numero di processi contenuti nel communicator `comm`**. Molto similmente, eseguire la funzione:

```
int MPI_Comm_rank(
   MPI_Comm   comm,
   int*       my_rank_p);
```

va a **scrivere all'indirizzo `my_rank_p` il rango del processo chiamante all'interno del comunicatore `comm`**. Diventa a questo punto molto più chiaro lo scopo delle variabili `my_rank` e `comm_sz` all'interno del programma visto: ogni processo che esegue il programma scriverà nella sua copia personale della variabile `my_rank` un intero diverso, e nell'`if` della riga 17 utilizziamo tale variabile per dividere le mansioni tra i vari processi, individuando il processo avente rango $0$; `comm_sz`, invece, servirà per permettere a tale processo di ricevere i `comm_sz - 1` messaggi mandati dagli altri processi, e stamparli.

A questo punto, del nostro esempio rimangono ignote le funzioni che si occupano della **comunicazione tra processi** effettiva: **`MPI_Send`** e **`MPI_Recv`**. Partiamo dalla prima:

```
int MPI_Send(
   void*         msg_buf_p,
   int           msg_size,
   MPI_Datatype  msg_type,
   int           dest,
   int           tag,
   MPI_Comm      communicator);
```

I primi tre argomenti riguardano il **contenuto del messaggio** mandato: **`msg_buf_p`** è un **puntatore al blocco di memoria** contenente i dati effettivi del messaggio da inviare; **`msg_size`** indica la **dimensione** del messaggio in questione (non è espressa in byte, ma in base al tipo di dato `msg_type`); **`msg_type`** permette di capire il **tipo** del messaggio, e dunque come leggerlo. Gli ultimi tre argomenti, invece, determinano la **destinazione del messaggio**: **`dest`** specifica il **rango del processo ricevente**; **`tag`** è un **intero non negativo**, che può essere utilizzato per distinguere eventuali messaggi che sarebbero identici altrimenti; **`communicator`** è il **communicator** all'interno del quale sta avvenendo lo scambio di messaggi (in programmi più complessi, può essere utile specificare communicator diversi in base al contesto, per evitare che certi messaggi vengano ricevuti dai processi sbagliati). Nel nostro esempio, la chiamata a questa funzione assume la seguente forma:

```
MPI_Send(greeting, strlen(greeting) + 1, MPI_CHAR, 0, 0, MPI_COMM_WORLD);
```

Ora che abbiamo conoscenza degli argomenti della funzione in questione, sappiamo che tale chiamata sta inviando il messaggio `greeting`, lungo `strlen(greeting) + 1` caratteri (il `+ 1` è necessario per includere il carattere `\0`, ossia il carattere di terminazione di una stringa in C), al processo avente rango `0` all'interno del comunicatore `MPI_COMM_WORLD`. Come si può facilmente notare, sia dalla sinossi vista poco fa che dall'esempio, **le funzioni di comunicazione MPI utilizzano un tipo speciale di dato, `MPI_Datatype`, per individuare i tipi di dato C** da utilizzare: questo perché quest'ultimi non possono essere passati come argomenti a una chiamata a funzione. Alcuni dei principali "tipi equivalenti", con annesso il loro corrispondente tipo C, sono elencati nella seguente tabella:

| Tipo di dato MPI     | Tipo di dato C       |
| -------------------- | -------------------- |
| `MPI_CHAR`           | `char`               |
| `MPI_SHORT`          | `short int`          |
| `MPI_INT`            | `int`                |
| `MPI_LONG`           | `long int`           |
| `MPI_LONG_LONG`      | `long long int`      |
| `MPI_UNSIGNED_CHAR`  | `unsigned char`      |
| `MPI_UNSIGNED_SHORT` | `unsigned short int` |
| `MPI_UNSIGNED`       | `unsigned int`       |
| `MPI_UNSIGNED_LONG`  | `unsigned long int`  |
| `MPI_FLOAT`          | `float`              |
| `MPI_DOUBLE`         | `double`             |
| `MPI_LONG_DOUBLE`    | `long double`        |
| `MPI_BYTE`           | `byte`               |

Vediamo, a questo punto, anche la funzione **`MPI_Recv`**:

```
int MPI_Recv(
   void*         msg_buf_p,
   int           buf_size,
   MPI_Datatype  buf_type,
   int           source,
   int           tag,
   MPI_Comm      communicator,
   MPI_Status*   status_p);
```

Notiamo subito una corrispondenza diretta tra i primi sei parametri di `MPI_Recv` e i sei di `MPI_Send`: i primi tre, infatti, sono un **puntatore al blocco di memoria** che conterrà i dati effettivi del messaggio ricevuto (**`msg_buf_p`**), la **dimensione** del messaggio in questione (**`buf_size`**), e il **tipo** del messaggio (**`buf_type`**); i seguenti tre, poi, sono il **rango del processo mittente** il messaggio (**`source`**), l'eventuale **tag** del messaggio in questione, che dovrà corrispondere con il parametro `tag` inserito nella corrispondente chiamata a `MPI_Send` (**`tag`**), e il **communicator** all'interno del quale avviene la comunicazione (**`communicator`**).

Per quanto riguarda l'argomento **`status_p`**, si tratta di un puntatore a una struttura `MPI_Status`, struttura che deve contenere sempre almeno tre membri:
- **`MPI_SOURCE`**,
- **`MPI_TAG`**,
- **`MPI_ERROR`**,

[TODO: parametro `status_p` (Libro: pag. 98 | Slides: 07 - Slide 30 - 31)]
___
##### Compilazione ed esecuzione

La **compilazione** ed **esecuzione** di un programma che utilizza MPI è leggermente diversa da quella di un normale programma C. Tipicamente, sulla maggior parte dei sistemi, la compilazione è gestita da **`mpicc`**, un wrapper del compilatore C `gcc`. Supponendo, ad esempio, che il programma visto poco fa sia scritto in un file chiamato `mpi_hello.c`, e di volerlo compilare in un eseguibile chiamato `mpi_hello`, tale compilazione potrà essere fatta tramite il seguente comando da terminale:

```
mpicc -g -Wall mpi_hello.c -o mpi_hello
```

Anche l'esecuzione è leggermente differente: si utilizza il comando **`mpiexec`**, e sarà necessario specificare il numero di processi che si vogliono eseguire tramite l'opzione **`-n num`**. Supponendo di voler eseguire `mpi_hello` con 4 processi, il comando sarà il seguente:

```
mpiexec -n 4 ./mpi_hello
``` 

È possibile anche effettuare il **debugging**, ma debuggare un programma parallelo è tipicamente più difficile di farlo su un programma sequenziale. Da terminale, quello che possiamo fare è utilizzare **`ddd`** su un determinato processo per ottenerne lo stato o il risultato. Ad esempio, eseguendo il seguente comando:

```
mpiexec -n 4 ./test : -n 1 ddd ./test : -n 1 ./test
```

verrà eseguito il 5° dei 6 processi totali in "modalità debugging", mentre gli altri verranno eseguiti normalmente.
___
##### Message matching

[[PSEM_03 - MPI#Le prime funzioni MPI|Un paio di paragrafi fa]], abbiamo introdotto le due funzioni cardine della comunicazione tra processi in MPI: `MPI_Send` e `MPI_Recv`. Queste due funzioni vanno utilizzate con cura, e per assicurare un corretto scambio di messaggi va praticato quello che possiamo definire **"message matching"**; in altre parole, ci si deve assicurare che le chiamate alle due funzioni siano compatibili tra loro, prevalentemente dal punto di vista dei loro parametri.

Per capire meglio, lavoriamo direttamente su due chiamate generalizzate, ossia:

```
MPI_Send(send_buf_p, send_buf_sz, send_type, dest, send_tag, send_comm);

MPI_Recv(recv_buf_p, recv_buf_sz, recv_type, src, recv_tag, recv_comm, &status);
```

Supponiamo che la chiamata a `MPI_Send` sia effettuata da un certo processo di rango $q$, mentre quella a `MPI_Recv` da un altro processo di rango $r$. In questo contesto, è banale osservare che il messaggio inviato da $q$ potrà essere ricevuto da $r$ solamente se:
- `recv_comm = send_comm`, ossia se **i due processi lavorano all'interno dello stesso communicator**;
- `recv_tag = send_tag`, ossia se **il tag del messaggio inviato è lo stesso di quello da ricevere**;
- `dest = r`, ossia se **il processo ricevente è effettivamente $r$**;
- `src = q`, ossia se **il processo mittente è effettivamente $q$**.

Tuttavia, seppur queste condizioni siano necessarie, esse non sono sufficienti per garantire una comunicazione di successo. Infatti, anche i parametri relativi al buffer di memoria del messaggio scambiato devono essere compatibili. Si possono individuare varie regole per assicurare al 100% questa compatibilità, ma in generale per la maggior parte dei casi basterà assicurarsi che `recv_type = send_type`, ossia che **il tipo del messaggio inviato sia lo stesso di quello da ricevere**, e che `recv_buf_sz >= send_buf_sz`, ossia che **la dimensione del buffer destinato alla ricezione del messaggio sia maggiore o uguale di quella del buffer che contiene il messaggio effettivamente inviato**.

Un caso degno di nota è anche quello in cui **un processo stia ricevendo messaggi da più processi, e il processo ricevente non è a conoscenza dell'ordine in cui i processi mittenti invieranno tali messaggi**. È il caso, ad esempio, in cui l'ipotetico processo $0$ delega del lavoro ai processi $1,\,2,\,\dots,$ `comm_sz - 1`, e quest'ultimi inviano i loro messaggi al processo $0$ solo quando sarà finito questo lavoro: se le mansioni svolte dai processi necessitano di un ammontare di tempo "imprevedibile", e il processo $0$ si pone in attesa di ricezione dai processi in ordine di rango, è perfettamente possibile che alcuni dei processi mittenti saranno bloccati in attesa di poter inviare il loro messaggio, sprecando tempo e risorse. Per evitare questo problema, è possibile utilizzare la **costante speciale `MPI_ANY_SOURCE`**, in corrispondenza alla chiamata `MPI_Recv` del processo ricevente, in modo da ricevere i messaggi nell'ordine in cui essi vengono inviati dai processi man mano che terminano le loro mansioni. Di seguito un esempio di utilizzo di questa tecnica:

```
for (int i = 1; i < comm_sz; i++)
{
   MPI_Recv(result, result_sz, result_type, MPI_ANY_SOURCE, result_tag, comm, MPI_STATUS_IGNORE);
   Process_result(result);
}
```

Similmente, è possibile che **un processo stia ricevendo più messaggi con tag diversi da un singolo processo, senza sapere in che ordine essi verranno inviati**: per ovviare a quest'altro problema, è possibile utilizzare ancora un'altra **costante speciale**, ossia **`MPI_ANY_TAG`**, sempre all'interno della chiamata a `MPI_Recv`.

Le due costanti speciali appena viste vengono anche definite "**wildcard arguments**", e in generale occorre fare alcune precisazioni per l'utilizzo degli stessi:
- **solo i processi riceventi possono utilizzare un wildcard argument**, mentre i processi mittenti dovranno sempre specificare rango del processo a cui inviare i messaggi e tag del messaggio;
- **non sono previsti wildcard arguments per i communicators**, dunque sia ricevente che mittente dovranno specificare il communicator all'interno del quale effettuare lo scambio di messaggi.
___
##### Come avviene concretamente lo scambio di messaggi?

In questo paragrafo, approfondiamo il **meccanismo concreto dello scambio di messaggi** da un processo all'altro. Nonostante molti dei dettagli a riguardo dipendano dal sistema considerato, è possibile trovare alcune somiglianze universali.

Innanzitutto, ovviamente, il processo mittente si occuperà di **"assemblare" il messaggio da inviare**: per fare ciò, si dovranno aggiungere ai dati "grezzi" tutte le informazioni necessarie alla loro trasmissione, come il rango del processo ricevente, il tag, il communicator, e le informazioni relative alla dimensione e al tipo del messaggio stesso. Una volta assemblato il messaggio, ci sono sostanzialmente due possibilità:
- il processo mittente può **trasmettere il messaggio**;
- il processo mittente può **bloccarsi**.

Nel primo caso, **il sistema MPI salverà il messaggio** (inclusi i dati aggiuntivi) nel suo spazio di memoria, tenendolo pronto per essere inviato al processo ricevente, e la chiamata a `MPI_Send` terminerà la sua esecuzione, restituendo un risultato. Nel secondo caso, invece, **il processo mittente attenderà di poter iniziare a trasmettere il messaggio**, e la chiamata a `MPI_Send` potrebbe non terminare immediatamente la sua esecuzione. Ciò ci fa capire che, **anche sapendo se la funzione `MPI_Send` ha restituito o meno qualcosa, non sappiamo se il messaggio è stato effettivamente inviato**: l'unica informazione che abbiamo, infatti, è l'occupazione o meno del buffer di memoria utilizzato per conservare tale messaggio. E se volessimo sapere se il messaggio è stato inviato? Oppure, se volessimo che `MPI_Send` restituisse subito, a prescindere dall'invio o meno del messaggio? Per questi scopi, MPI fornisce altre funzioni, che vedremo [[in seguito]].

L'implementazione tipica di `MPI_Send` ha una **dimensione di "troncamento" predefinita**, o "**cutoff size**": solitamente, se un messaggio ha **dimensioni minori della cutoff size**, esso viene subito copiato sul buffer di memoria provvisorio gestito da MPI, la chiamata a `MPI_Send` ritorna immediatamente e il buffer del messaggio ritorna utilizzabile, anche se il ricevente non ha ancora iniziato a ricevere il messaggio; al contrario, se il messaggio **supera le dimensioni della cutoff size**, MPI preferisce bloccare la chiamata a `MPI_Send` e inviare piuttosto una "Request to Send", un piccolo messaggio di controllo per gestire la comunicazione, aspettando che il processo ricevente sia pronto per lo scambio (in corrispondenza cioè a una chiamata `MPI_Recv`), e la chiamata ritornerà solo quando quest'ultimo sarà effettivamente iniziato. Il primo approccio viene detto "**invio buffered**", o anche "**protocollo eager**", mentre il secondo viene detto "**invio sincrono**", o anche "**protocollo rendezvous**". Mentre il **protocollo eager** garantisce una **bassissima latenza** e **impedisce al mittente di bloccarsi**, esso **richiede più spazio in memoria** e **consuma risorse** per fare le copie intermedie dei dati; invece, il protocollo rendezvous garantisce **l'assenza di copie intermedie** dei dati da scambiare, ma aggiunge un **costo di latenza** per lo scambio dei messaggi iniziali e **mantiene il mittente bloccato** finché il destinatario non si renderà disponibile. Avendo ben chiara questa particolarità del funzionamento di `MPI_Send`, ci si può facilmente convincere dei rischi di **deadlock** che vengono con essa: se, ad esempio, due processi eseguono contemporaneamente una chiamata `MPI_Send` uno verso l'altro, e solo dopo fanno le rispettive chiamate a `MPI_Recv`, c'è un rischio che i due processi si blocchino per sempre, in particolare nel caso di messaggi di dimensioni elevate (e dunque di utilizzo del protocollo rendezvous). In questi casi, si dovranno utilizzare varianti asincrone oppure la funzione `MPI_Sendrecv`, che vedremo in seguito. [TODO: Link per MPI_Sendrecv e varianti asincrone] 

A differenza di `MPI_Send`, **`MPI_Recv` è sempre una chiamata bloccante**, e blocca il processo chiamante **finché non viene ricevuto il messaggio corrispondente a tale chiamata**. Dunque, nel momento in cui una chiamata a `MPI_Recv` ritorna, sappiamo per certo che il messaggio è stato ricevuto e si trova nel buffer di memoria di destinazione (a meno che non ci sia stato un qualche errore, cosa che possiamo sapere con un controllo sul codice restituito).

Un altro aspetto fondamentale da sapere è che **MPI impone che i messaggi debbano essere "non-overtaking"**: in altre parole, se un processo $q$ invia due messaggi a un processo $r$, allora il primo messaggio inviato deve essere necessariamente a disposizione di $r$ prima del secondo. **Non c'è alcuna restrizione**, tuttavia, **sull'arrivo di messaggi da processi diversi**: in altre parole, se due processi $q$ e $t$ inviano entrambi un messaggio a un processo $r$, e magari $q$ lo invia prima di $t$, non è comunque necessario che il messaggio inviato da $q$ sia disponibile prima di quello inviato da $t$.
___
## La regola del trapezoide su MPI

Utilizziamo le informazioni che abbiamo scoperto finora per risolvere un problema un po' più complesso e utile: scriviamo un programma che implementi la **regola del trapezoide**, utile per calcolare le integrazioni, utilizzando MPI.

##### L'idea di base e l'implementazione sequenziale

Prima di proseguire, ricordiamo di cosa stiamo effettivamente parlando. La regola del trapezoide viene utilizzata per **approssimare l'area sottesa al grafico di una funzione $f(x)$**, ossia della figura delimitata da $f(x)$, da due linee verticali e dall'asse $x$. L'idea di base è dividere l'intervallo di interesse sull'asse $x$ in $n$ sotto-intervalli, approssimare l'area sottesa al grafico in ciascun sotto-intervallo con un trapezoide (di cui la base sarà la porzione dell'asse $x$, i lati verticali saranno delle linee verticali passanti per gli estremi di tale porzione, e il lato superiore è la secante al grafico che congiunge i due punti in cui le linee verticali intersecano quest'ultimo), e in seguito calcolare l'area di ciascun trapezoide generato utilizzando la seguente formula:
$$A=\frac{b}{2}[f(x_{i})+f(x_{i+1})]$$
dove $x_{i}$ e $x_{i+1}$ sono i due estremi del sotto-intervallo (e dunque della base del trapezoide), $b=x_{i+1}-x_{i}$, è la lunghezza della base del trapezoide, e $f(x_{i})$ e $f(x_{i+1})$ sono le lunghezze dei due lati verticali del trapezoide. Per capire meglio cosa si sta facendo, si guardi la seguente immagine, che mostra il passaggio da area sottesa effettiva e area sottesa approssimata:

![[trapezoidalrule_es.png]]

Naturalmente, gli $n$ sotto-intervalli scelti avranno tutti la stessa lunghezza, dunque indicando con $a$ e $b$ i punti con cui la coppia di linee verticali più esterna interseca l'asse $x$, possiamo affermare in generale che tutti gli $n$ trapezoidi creati avranno base:
$$b=\frac{b-a}{n}$$
Ciò vuol dire che, indicando con $x_{0}$ l'estremo più a sinistra dell'intervallo considerato, e $x_{n}$ l'estremo più a destra dello stesso intervallo, abbiamo che:
$$x_{0}=a\,\,\,\,\,\,\,\,\,\,x_{1}=a+h\,\,\,\,\,\,\,\,\,\,x_{2}=a+2h\,\,\,\,\,\,\,\,\,\,\dots\,\,\,\,\,\,\,\,\,\,x_{n-1}=a+(n-1)h\,\,\,\,\,\,\,\,\,\,x_{n}=b$$
il che porta la somma totale delle aree dei trapezoidi a essere:
$$A_{tot}=b\,\left[ \frac{f(x_{0})}{2}+f(x_{1})+f(x_{2})+\,\dots\,+f(x_{n-1})+\frac{f(x_{n})}{2} \right]$$
Perciò, 

[Slides: 07 - Slide 65/71]
[Libro: pag. 101/103]
___
## Funzioni di MPI non-bloccanti

Le funzioni `MPI_Send` e `MPI_Recv`, seppur ben funzionanti e adatte al loro scopo, presentano dei limiti, principalmente nella loro **natura bloccante**: in corrispondenza di una chiamata a queste due funzioni, il processo chiamante dovrà necessariamente fermarsi e aspettare che il buffer di memoria venga copiato, o che il trasferimento del messaggio venga completato, prima di procedere con l'esecuzione del codice seguente. Ciò porta inevitabilmente a tempi morti nella CPU.

Per ovviare a questo problema, quando possibile, MPI fornisce anche delle **funzioni non-bloccanti**, identificate dal prefisso **`I`** di "Immediate", che permettono di **massimizzare la concorrenza** dato che **ritornano immediatamente non appena viene richiesta la comunicazione**. Questo approccio permette una maggiore sovrapposizione di calcolo e comunicazione: in parole povere, mentre il trasferimento dei dati viene effettuato, la CPU potrà comunque eseguire altre porzioni di codice e andare avanti nel programma. Naturalmente, però, **è anche richiesto un maggior grado di controllo**: il processo mittente dovrà infatti assicurarsi che il buffer sia riutilizzabile e modificabile prima di farlo, mentre il processo ricevente dovrà assicurarsi che la ricezione sia finita prima di leggere i dati.

In questo capitolo, andremo ad approfondire le principali funzioni che permettono di gestire la comunicazione tra processi in modo non bloccante, ossia:
- **`MPI_Isend`**;
- **`MPI_Ibsend`**;
- **`MPI_Issend`**;
- **`MPI_Irecv`**;
- **`MPI_Wait`**;
- **`MPI_Test`**.

##### `MPI_Isend`

La funzione **`MPI_Isend`**, la cui **sinossi** è:

```
int MPI_Isend(
   void*          buf,
   int            count,
   MPI_Datatype   datatype,
   int            dest,
   int            tag,
   MPI_Comm       comm,
   MPI_Request*   req);
```

ha come scopo **iniziare l'invio di un messaggio** e di **ritornare immediatamente**. Analizziamo meglio i suoi **parametri**:
- **`void* buf`** è un puntatore al buffer di memoria che contiene i dati da inviare;
- **`int count`** è la dimensione dei dati contenuti nel buffer (espressa in numero di "elementi", non in byte);
- **`MPI_Datatype datatype`** è il tipo di dato inviato;
- **`int dest`** è il rango del processo ricevente all'interno del communicator in cui sta avvenendo la comunicazione;
- **`int tag`** è il tag del messaggio;
- **`MPI_Comm comm`** è il communicator all'interno del quale sta avvenendo la comunicazione;
- **`MPI_Request* req`** è un puntatore a una variabile di tipo **`MPI_Request`**, che verrà modificata dalla chiamata e utilizzata eventualmente per verificare lo status dell'operazione in corso.
___
##### `MPI_Ibsend`, `MPI_Issend` e `MPI_Irsend`

[Slides: 07 - Slide 51/53]
___
##### `MPI_Irecv`

La funzione **`MPI_Irecv`**, la cui **sinossi** è:

```
int MPI_Irecv(
   void*          buf,
   int            count,
   MPI_Datatype   datatype,
   int            source,
   int            tag,
   MPI_Comm       comm,
   MPI_Request*   req);
```

ha come scopo **iniziare la ricezione di un messaggio** e di **ritornare immediatamente**, non attendendo dunque l'arrivo di tutti i dati. Analizziamo meglio i suoi **parametri**:
- **`void* buf`** è un puntatore al buffer di memoria che conterrà i dati ricevuti;
- **`int count`** è la dimensione dei dati contenuti nel buffer (espressa in numero di "elementi", non in byte);
- **`MPI_Datatype datatype`** è il tipo di dato ricevuto;
- **`int source`** è il rango del processo mittente all'interno del communicator in cui sta avvenendo la comunicazione;
- **`int tag`** è il tag del messaggio;
- **`MPI_Comm comm`** è il communicator all'interno del quale sta avvenendo la comunicazione;
- **`MPI_Request* req`** è un puntatore a una variabile di tipo **`MPI_Request`**, che verrà modificata dalla chiamata e utilizzata eventualmente per verificare lo status dell'operazione in corso.
___
##### `MPI_Wait`

[Slides: 07 - Slide 49 - 50]
___
##### `MPI_Test`

[Slides: 07 - Slide 49 - 50]
___

[Slides: 07 - Slide 39/42 - 57 - 58 - 60 - 61]
[Libro: pag. ]
___