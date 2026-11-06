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

[TODO: Spiegazione (LIBRO: pag. 94)]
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
___

[LIBRO: pag. 91]
[SLIDES: 07 - Slide ]