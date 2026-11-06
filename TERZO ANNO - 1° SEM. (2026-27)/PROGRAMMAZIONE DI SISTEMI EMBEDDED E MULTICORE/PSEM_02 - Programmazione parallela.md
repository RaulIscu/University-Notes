[TODO: Introduzione (06 - Slide 2/10)]

Quando si parla di parallelismo e di "programmazione parallela", tendenzialmente si fa una distinzione tra **due tipi di parallelismo** principali:
- il **parallelismo sui task**;
- il **parallelismo sui dati**.

Il primo effettua la parallelizzazione **dividendo il lavoro da svolgere in vari task**, e **distribuendo quest'ultimi tra i core disponibili**; invece, il secondo la effettua **dividendo i dati su cui viene svolto un unico lavoro**, e **distribuendo quest'ultimi tra i core disponibili**. In altre parole, possiamo vedere il parallelismo sui task come una sorta di "pipeline", in cui ogni core svolge un task diverso e contribuisce a suo modo al raggiungimento dell'obiettivo (**parallelismo temporale**); il parallelismo sui dati invece è più "uniforme", nel senso che tutti i core svolgeranno operazioni molto simili, ma su porzioni diversi dei dati a disposizione (**parallelismo spaziale**). Per comprendere meglio questa dualità, si può pensare a un esempio: supponendo di essere un professore, di avere 300 esami da valutare, tutti composti da 15 domande, e di avere a disposizione 3 assistenti per correggerli, un approccio parallelo sui dati potrebbe essere far correggere 100 esami a ogni assistente, mentre un approccio parallelo sui task potrebbe essere far correggere le prime 5 domande a un assistente, le seconde 5 a un altro e le ultime 5 all'ultimo rimasto. 

[TODO: Esempio (06 - Slide 14 - 15)]

In un programma parallelizzato, **ogni core svolge il proprio lavoro in modo indipendente**: ciò implica che, per quanto riguarda la scrittura del codice relativo alla mansione svolta da un singolo core, essa non si discosta di molto dalla scrittura di un tipico programma sequenziale. La difficoltà sorge nella **coordinazione tra i core**, fondamentale per vari motivi:
- tipicamente un programma parallelizzato dovrà far **comunicare** i core tra loro, in modo da giungere a un risultato unico (ad esempio, un core potrebbe dover inviare il risultato del suo lavoro a un altro, in modo da permettere anche al secondo di svolgere la sua mansione);
- ai fini dell'efficienza del programma, ci deve essere un **bilanciamento del carico di lavoro** tra i core coinvolti, in modo che tutti i core abbiano pressoché lo stesso ammontare di lavoro da svolgere e non si debba aspettare nessuno;
- visto che ogni core lavora indipendentemente, ci dovrà essere una **sincronizzazione** tra di essi, principalmente per evitare che dei core lavorino su dati non validi.

In questo corso, approfondiremo la programmazione parallela utilizzando principalmente **4 estensioni dell'API di [[PSEM_01 - Programmazione in C|C]]**:
- **MPI**, o **Message-Passing Interface**;
- **OpenMP**;
- **PThreads**, o **Posix Threads**;
- **CUDA**.

Esistono anche altre librerie, di livello più alto, tuttavia eviteremo di approfondirle dato che preferiscono rinunciare a parte della loro efficienza in favore dell'astrazione e della comodità d'uso. Ciascuna delle estensioni appena elencate si utilizza in contesti diversi, e per capire meglio di cosa stiamo parlando conviene fare una distinzione tra diversi "**sistemi paralleli**". Innanzitutto, una prima divisione può essere fatta tra:
- sistemi "**shared-memory**", in cui **i core possono accedere tutti alla stessa memoria condivisa**, e in cui sarà dunque necessario coordinare i core, esaminando e aggiornando locazioni di memoria condivise;
- sistemi "**distributed-memory**", in cui **ogni core ha una sua memoria privata**, e in cui i core potranno comunicare esplicitamente solo tramite scambio di messaggi.

Un'altra distinzione può essere fatta tra:
- sistemi **MIMD**, o "**Multiple-Instruction Multiple-Data**", in cui **ogni core ha la propria unità di controllo**, e può **lavorare indipendentemente dagli altri**;
- sistemi **SIMD**, o "**Single-Instruction Multiple-Data**", in cui **i core condividono le unità di controllo**, e dunque **devono eseguire le stesse istruzioni** (o alternativamente rimanere a riposo).

A questo punto, possiamo categorizzare le 4 estensioni che abbiamo nominato in precedenza sulla base del tipo di sistema in cui lavorano:

![[parallel_systems.png]]

[TODO: Concorrenza, parallelismo e distribuzione (06 - Slide 24)]
[06 - Slide 26/31]
