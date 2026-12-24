+++
title = "Principio di indeterminazione"
description = "Il principio di indeterminazione stabilisce che la posizione e la quantità di moto di una particella non possono essere definite entrambe con precisione arbitraria: il prodotto delle loro indeterminazioni non può scendere sotto un valore minimo fissato dalla costante di Planck."
date = "2026-12-02"
anteprima = "immagini/anteprima-principio-di-indeterminazione.jpg"
draft = false
+++

{{< katex />}}

{{% box tipo="definizione" titolo="" %}}
Il principio di indeterminazione stabilisce che la posizione di una particella e la sua [quantità di moto]({{< relref "/dizionario/quantita-di-moto-o-momento-lineare/" >}}) non possono essere definite entrambe con precisione arbitraria. Se $\Delta x$ è l'indeterminazione sulla posizione e $\Delta p$ quella sulla quantità di moto, il loro prodotto non può essere minore di un valore fissato dalla costante di Planck ridotta[^planck]: $\Delta x\,\Delta p \geq \hbar/2$. Il limite non dipende dalla qualità degli strumenti, ma dalla natura ondulatoria delle particelle.
{{% /box %}}

[^planck]: La **costante di Planck** $h$ è la costante fondamentale della meccanica quantistica. Fu introdotta da Max Planck nel 1900 per spiegare lo spettro della radiazione di [corpo nero]({{< relref "/dizionario/corpo-nero/" >}}) e dal 2019 il suo valore è fissato per definizione in $h = 6{,}62607015 \times 10^{-34}\,\text{J\,s}$. La **costante di Planck ridotta** $\hbar$, che si legge "acca tagliato", è la stessa costante divisa per $2\pi$: $\hbar = h/2\pi \approx 1{,}0546 \times 10^{-34}\,\text{J\,s}$. Compare in quasi tutte le formule della meccanica quantistica, perché le onde si descrivono in modo naturale con gli angoli, misurati in radianti.

## Il nome

Werner Heisenberg, che formulò il principio di indeterminazione nel 1927, in realtà non lo chiamò così. Parlò di **relazioni** e descrisse il limite soprattutto in termini di 'imprecisione'. Pochi mesi dopo il fisico americano Earle Hesse Kennard, che trascorreva un anno sabbatico in Europa, pubblicò sulla stessa rivista dell'articolo di Heisenberg, la tedesca *Zeitschrift für Physik*, uno studio in cui parlava di 'legge di indeterminazione'. Nel 1929 il termine 'principio' era già in uso: il fisico Howard Percy Robertson intitolò *The Uncertainty Principle* la [breve nota](https://journals.aps.org/pr/abstract/10.1103/PhysRev.34.163) con cui generalizzò la relazione.

## L'articolo di Heisenberg e il microscopio a raggi gamma

Nel 1927 la meccanica quantistica era nata da pochissimo. Heisenberg, che lavorava a Copenaghen nell'istituto di Niels Bohr, si chiese che cosa significassero concetti come **posizione** e **velocità** quando li si applica a un elettrone. La sua risposta fu che il significato di una grandezza è dato dagli esperimenti con cui la si misura. Nel suo [celebre articolo](https://doi.org/10.1007/BF01397280), pubblicato sulla *Zeitschrift für Physik*, esaminò quindi come si potrebbe misurare la posizione di un elettrone.

Il procedimento più semplice è illuminarlo e osservarlo al microscopio. La precisione con cui un microscopio individua un oggetto dipende dalla [lunghezza d'onda]({{< relref "/dizionario/lunghezza-donda/" >}}) della luce usata: minore è la lunghezza d'onda, più l'immagine è precisa[^nitidezza]. In linea di principio si potrebbe costruire un microscopio a [raggi gamma]({{< relref "/dizionario/spettro-elettromagnetico/" >}}), con lunghezze d'onda arbitrariamente piccole, e determinare la posizione dell'elettrone con la precisione voluta. Heisenberg osservò però che per vedere un elettrone bisogna che almeno un [fotone]({{< relref "/dizionario/fotone/" >}}) lo colpisca. Come risultato di questa interazione, un fotone di lunghezza d'onda maggiore raggiunge il microscopio, mentre l'elettrone riceve una spinta: è il fenomeno noto come **effetto Compton**[^compton]. La quantità di moto di un fotone cresce al diminuire della sua lunghezza d'onda: quanto più precisamente si vuole vedere dove si trova l'elettrone, tanto minore deve essere la lunghezza d'onda del fotone e più forte, di conseguenza, la spinta che esso impartisce all'elettrone.

[^nitidezza]: Quando la luce attraversa l'apertura di una lente si allarga leggermente, un fenomeno chiamato **diffrazione**. Per questo l'immagine di un punto non è un punto, ma una piccola macchia. Secondo la teoria del microscopio sviluppata da Ernst Abbe nel 1873, la distanza minima fra due dettagli che si riescono a distinguere è circa $\lambda/(2\sin\alpha)$, dove $\lambda$ è la lunghezza d'onda della luce e $\alpha$ la metà dell'angolo del cono di luce che, partendo dall'oggetto, entra nella lente. I dettagli molto più piccoli della lunghezza d'onda non si distinguono, così come le onde del mare passano attorno a un piccolo palo quasi senza esserne disturbate. Con lunghezze d'onda sempre più piccole e un'apertura il più ampia possibile si possono quindi distinguere, in linea di principio, dettagli sempre più piccoli.

[^compton]: L'**effetto Compton** è l'interazione fra un fotone e un elettrone libero, studiata da Arthur Holly Compton nel 1923. Il fotone incidente scompare e al suo posto compare un fotone di energia minore, quindi di lunghezza d'onda maggiore, che si allontana in un'altra direzione. La differenza di energia e di quantità di moto passa all'elettrone, che rincula. L'effetto fu una delle prove decisive che la luce si comporta anche come un insieme di particelle.

Una spinta forte, da sola, non renderebbe incerta la quantità di moto dell'elettrone. Se si conoscessero la direzione da cui arriva il fotone che entra nel microscopio e la sua lunghezza d'onda, le leggi di conservazione dell'energia e della quantità di moto permetterebbero di calcolare la spinta e di tenerne conto. Nel testo inviato alla rivista Heisenberg non aveva affrontato questo punto: aveva ragionato soltanto sul fatto che la spinta cambia la quantità di moto dell'elettrone in modo improvviso, nell'istante stesso in cui si cerca di determinarne la posizione, interferendo con il tentativo. 

Fu Bohr a indicargli che cosa impedisce di calcolare la spinta, quando l'articolo era già in bozze, e Heisenberg lo riportò in una nota aggiunta alla fine del testo. Un microscopio raccoglie la luce attraverso l'obiettivo, una lente di una certa larghezza. I fotoni che si allontanano dall'elettrone e raggiungono l'obiettivo possono quindi viaggiare lungo direzioni diverse, comprese in un **cono** che ha il vertice nell'elettrone e la base sul bordo della lente. La larghezza di questo cono, misurata dall'angolo al suo vertice, si chiama **apertura**: è tanto maggiore quanto più la lente è larga e vicina all'elettrone. Il compito della lente è far convergere nello stesso punto dell'immagine tutta la luce che parte da un punto dell'oggetto, qualunque sia la direzione in cui ha attraversato il cono. A causa del modo in cui la lente raccoglie la luce, l'immagine da essa formata dice soltanto che il fotone è passato attraverso l'obiettivo, ma non attraverso quale sua parte. *Non è possibile,* quindi, *risalire alla direzione in cui il fotone si è allontanato dall'elettrone.*

{{< figura 
src="immagini/microscopio-heisenberg.svg" 
width="70%"
alt="Schema del microscopio di Heisenberg: fotone incidente, punto dell'interazione, cono di luce, lente, occhio dell'osservatore e spinte possibili subite dall'elettrone" caption="Schema del microscopio ideale di Heisenberg. Il fotone incidente interagisce con l'elettrone e un fotone diffuso entra nell'obiettivo lungo una direzione qualsiasi interna al cono di luce, il cui semiangolo è α. La lente fa convergere tutti questi percorsi nello stesso punto dell'immagine, quindi dall'immagine non si può risalire alla direzione da cui il fotone è partito. Le frecce verdi mostrano le spinte che l'elettrone riceverebbe se il fotone fosse passato dai due bordi della lente, e i pallini scuri le posizioni a cui lo porterebbero. La spinta effettiva può essere una qualunque fra queste due. Non si sa, dunque, in quale direzione l'elettrone si stia muovendo. Crediti: Michele Diodati/Claude" >}}

Quella direzione, però, servirebbe per calcolare la spinta. La quantità di moto è una **grandezza vettoriale**: è definita non solo dalla sua intensità, ma anche dalla direzione in cui la particella si muove. *Anche se si conosce l'intensità della spinta, l'incertezza sulla direzione in cui è avvenuta rende incerta la quantità di moto dell'elettrone*. Nell'urto tra il fotone e l'elettrone la quantità di moto totale si conserva: quella che l'elettrone riceve è la differenza fra la quantità di moto del fotone incidente, che è nota, e quella del fotone che si allontana. È come nell'urto fra due palle da biliardo: se si conosce la direzione da cui arriva la prima palla e si sa esattamente in quale direzione essa rimbalza dopo l'urto, si può calcolare in quale direzione è stata spinta l'altra; ma, se la direzione in cui la prima rimbalza è nota solo entro un certo **intervallo**, anche la spinta ricevuta dalla seconda sarà nota solo entro un dato intervallo. 

L'incertezza sulla spinta ricevuta dall'elettrone è tanto maggiore quanto maggiore è la quantità di moto del fotone, cioè quanto minore è la sua lunghezza d'onda, e quanto più ampio è il cono: la medesima incertezza sulla direzione produce un'incertezza tanto maggiore sulla quantità di moto quanto più grande è la quantità di moto in gioco. Il principio è lo stesso di un errore di mira in un tiro al bersaglio: chi sbaglia di un grado la direzione di un tiro manca di poco un bersaglio vicino, ma manca di molto un bersaglio lontano, anche se l'errore sull'angolo resta lo stesso.

{{< figura 
src="immagini/errore-di-mira.svg" 
width="70%"
alt="Errore di mira: tre frecce che partono dallo stesso punto entro lo stesso angolo producono uno scarto piccolo su un bersaglio vicino e uno scarto grande su un bersaglio lontano"
caption="Lo stesso errore sulla direzione produce uno scarto tanto maggiore quanto più lunghe sono le frecce. Nel microscopio di Heisenberg la lunghezza della freccia corrisponde alla quantità di moto del fotone diffuso, l'angolo all'apertura del cono e lo scarto all'incertezza sulla spinta ricevuta dall'elettrone. Crediti: Michele Diodati/Claude" >}}

Restringere il cono non risolve il problema, perché la nitidezza dell'immagine dipende anche dall'apertura dell'obiettivo: un'apertura minore forma immagini meno nitide e la posizione diventa più incerta. Una lunghezza d'onda minore o un cono più ampio migliorano la precisione sulla posizione, ma aumentano l'incertezza sulla quantità di moto. Una lunghezza d'onda maggiore o un cono più stretto fanno il contrario: peggiorano la precisione sulla posizione dell'elettrone, ma rendono più precisa l'informazione sulla sua quantità di moto. Quanto più precisamente si determina la posizione, tanto meno precisamente si conosce la quantità di moto e viceversa.

Nel testo dell'articolo Heisenberg aveva espresso il legame fra le due precisioni con una relazione molto semplice. Se $q_1$ è la precisione con cui si conosce la posizione e $p_1$ quella con cui si conosce la quantità di moto, scrisse:

$$
p_1\, q_1 \sim h
$$

Il simbolo $\sim$ significa "dello stesso ordine di grandezza", $h$ è la costante di Planck: la relazione non era ancora una disuguaglianza[^disuguaglianza] esatta, ma una stima. Heisenberg notò che essa esprimeva in forma precisa un'idea già usata nella fisica statistica. La costante di Planck ha le dimensioni di una lunghezza moltiplicata per una quantità di moto, come il prodotto $p_1\, q_1$. In un grafico che ha la posizione su un asse e la quantità di moto sull'altro, $h$ corrisponde quindi a un'area. Nella fisica statistica si divideva questo grafico in celle di area $h$ e si considerava ogni cella come un unico stato di moto: due stati che cadono nella stessa cella non si possono distinguere. È la stessa idea su cui si basa il calcolo della [pressione di degenerazione]({{< relref "/dizionario/pressione-di-degenerazione/#contare-gli-stati-disponibili" >}}).

[^disuguaglianza]: Mentre un'uguaglianza afferma che due quantità sono uguali, una **disuguaglianza** confronta due quantità che possono essere diverse. Alcune disuguaglianze escludono che le due quantità siano uguali: affermano che una è maggiore ($>$) o minore ($<$) dell'altra. Altre ammettono anche l'uguaglianza: affermano che una quantità è maggiore o uguale ($\geq$), oppure minore o uguale ($\leq$), all'altra. Nel principio di indeterminazione si usa il simbolo $\geq$: per esempio, la disuguaglianza $x \geq 6$ è soddisfatta da qualsiasi numero $x$ uguale a $6$ o maggiore di $6$. Applicata al principio, fissa un **limite inferiore**: il prodotto delle due indeterminazioni può essere uguale al valore indicato o maggiore, ma mai minore.

{{< figura 
src="immagini/celle-h.svg" 
width="90%"
alt="A sinistra, due rettangoli della stessa area h, uno largo e basso, l'altro stretto e alto, in un grafico con la posizione in orizzontale e la quantità di moto in verticale. A destra, lo stesso grafico diviso in celle rettangolari di area h: due punti viola nella stessa cella e un punto arancione in un'altra cella"
caption="A sinistra, due celle della stessa area $h$ con forme diverse, in un grafico che ha la posizione su un asse e la quantità di moto sull'altro: ridurre un lato obbliga ad allungare l'altro, come nella relazione di Heisenberg. A destra, lo stesso grafico diviso in celle di area $h$: i due stati viola cadono nella stessa cella e non si possono distinguere, quello arancione cade in un'altra cella ed è uno stato diverso. Crediti: Michele Diodati/Claude" >}}

Heisenberg trasse dalla relazione una conseguenza di portata universale. Il principio di causalità afferma che, conoscendo con esattezza il presente, si può calcolare il futuro. Secondo Heisenberg non è sbagliata la conclusione, ma la premessa: *il presente non si può conoscere in tutti i suoi dettagli* e quindi le previsioni della meccanica quantistica possono essere soltanto **probabilistiche**.

Nella nota aggiunta dopo le osservazioni di Bohr, Heisenberg riconobbe anche che l'indeterminazione non nasce soltanto dal cambiamento improvviso della quantità di moto dell'elettrone prodotto dall'urto con il fotone, ma dal fatto che per descrivere una particella occorre tener conto sia del suo aspetto corpuscolare sia di quello ondulatorio.

## L'origine ondulatoria dell'indeterminazione

Nel 1924 Louis de Broglie aveva proposto che a ogni particella sia associata un'onda, con una lunghezza d'onda inversamente proporzionale alla sua quantità di moto:

$$
\lambda = \frac{h}{p}
$$

In questa formula $\lambda$ è la lunghezza d'onda, $h$ è la costante di Planck e $p$ è la quantità di moto della particella. È la stessa relazione che vale per i fotoni. De Broglie pensava a un'onda che accompagna la particella nel suo moto. Nella meccanica quantistica, sviluppata negli anni immediatamente successivi, l'onda assunse un significato diverso: non accompagna una particella che percorre una traiettoria precisa, ma descrive per intero lo stato della particella. La meccanica quantistica, nella sua formulazione standard, non prevede un corpuscolo nascosto, dotato di una posizione e di una quantità di moto definite, che l'onda si limiterebbe a guidare[^bohm]. Nel 1926 Max Born [diede](https://doi.org/10.1007/BF01397477) l'interpretazione oggi accettata: l'ampiezza[^ampiezza] dell'onda in una certa posizione, elevata al quadrato, dà la **probabilità** di trovare la particella in quella posizione. Dove l'onda è intensa, la particella si trova con alta probabilità; dove l'ampiezza è nulla, la particella non si trova mai.

[^bohm]: L'idea di de Broglie fu [ripresa](https://doi.org/10.1103/PhysRev.85.166) nel 1952 dal fisico statunitense David Bohm, secondo il quale una particella ha sempre una posizione precisa ed è guidata da un'onda. L'interpretazione di Bohm, seguita da una minoranza di fisici, dà le stesse previsioni della meccanica quantistica standard e nessun esperimento può distinguerle. Le traiettorie che ipotizza non si possono osservare con una precisione migliore di quella consentita dal principio di indeterminazione e, come hanno mostrato gli esperimenti sulle disuguaglianze di Bell, dipendono istantaneamente da ciò che accade in luoghi anche molto lontani.

[^ampiezza]: L'**ampiezza** di un'onda è l'altezza delle sue creste misurata dal livello medio, cioè la metà della distanza fra la cima di una cresta e il fondo di una valle. Non va confusa con il livello dell'onda in un dato istante: in ogni posizione attraversata dall'onda il livello sale e scende continuamente, oscillando fra la cima della cresta e il fondo della valle. L'ampiezza può essere la stessa in tutte le posizioni, come in un'onda regolare, oppure cambiare da una posizione all'altra, come nelle onde prodotte da un sasso caduto in uno stagno, che si attenuano allontanandosi dal centro. L'**intensità** dell'onda cresce con il quadrato dell'ampiezza: per la luce determina la luminosità, per il suono il volume. Un'onda è intensa dove la sua ampiezza è grande. Nel caso della luce, i punti più luminosi sono quelli dove arriva il maggior numero di fotoni.

Una particella con una quantità di moto perfettamente definita ha, per la relazione di de Broglie, una sola lunghezza d'onda. L'onda che la descrive è perfettamente regolare: si ripete identica senza inizio né fine e le sue creste hanno tutte la stessa altezza, in qualunque punto dello spazio. Poiché l'ampiezza dell'onda indica la probabilità di trovare la particella, quest'ultima ha la stessa probabilità di trovarsi in qualunque punto: la sua posizione è del tutto indeterminata.

{{< figura 
src="immagini/onda-regolare.svg" 
width="75%"
alt="In alto, un'onda regolare disegnata in un istante, compresa fra due linee tratteggiate che indicano la stessa ampiezza ovunque, e sotto di essa un asse delle posizioni con quattro punti segnati in corrispondenza di una cresta, di un punto di zero, di una valle e di una posizione intermedia. In basso, una fascia uniforme che rappresenta la probabilità di trovare la particella, uguale ovunque, con frecce che indicano che la particella potrebbe trovarsi in ciascuna di quelle posizioni"
caption="Un'onda perfettamente regolare, che si ripete identica senza inizio né fine. **In alto**, l'onda in un solo istante: in alcune posizioni la curva si trova su una cresta, in altre in una valle, in altre ancora passa per lo zero. Un attimo dopo l'onda è avanzata e in ogni posizione il livello è cambiato, ma senza mai uscire dalle linee tratteggiate: l'ampiezza, cioè l'altezza delle creste misurata dal livello medio, è la stessa ovunque. **In basso**, la probabilità di trovare la particella, che dipende dall'ampiezza e non dal livello della curva in un dato istante. I quattro punti segnati sull'asse sono quattro posizioni diverse nello spazio, considerate nello stesso istante: la particella potrebbe trovarsi in ciascuna di esse con la stessa probabilità, come in qualunque altra posizione lungo l'asse. Crediti: Michele Diodati/Claude" >}}

Per descrivere una particella la cui posizione sia nota con una certa precisione serve un'onda la cui ampiezza sia grande in una piccola regione e piccola o nulla altrove. Un'onda del genere, però, non può avere **una sola lunghezza d'onda**, perché un'onda con una sola lunghezza d'onda ha la stessa ampiezza ovunque. All'inizio dell'Ottocento il matematico Joseph Fourier mostrò che *qualunque forma d'onda si può ottenere sommando onde regolari di lunghezze d'onda diverse*: per ottenere un'onda concentrata in una regione, bisogna scegliere onde regolari che si rafforzino in quella regione e si annullino altrove. Il risultato è un **pacchetto d'onde**. 

Più il pacchetto è stretto, più ampio deve essere l'intervallo di lunghezze d'onda che lo compongono. Onde con la stessa lunghezza d'onda non servono allo scopo: sommandole si ottiene ancora un'onda con quella lunghezza d'onda, con un'ampiezza maggiore o minore, ma sempre uguale in ogni punto. Il motivo per cui servono lunghezze d'onda diverse si capisce considerando due sole onde. Dove le creste delle due onde coincidono, le onde si rafforzano. Allontanandosi da quel punto, però, l'onda con la lunghezza d'onda minore accumula creste più in fretta dell'altra: le due onde si sfasano a poco a poco, finché la cresta di una cade sulla valle dell'altra e le due onde si annullano. Quanto più le due lunghezze d'onda sono diverse, tanto prima le onde si sfasano e tanto più stretta è la regione in cui si rafforzano. Due sole onde, però, tornano a rafforzarsi più avanti, a intervalli regolari: la loro somma forma una serie di gruppi di creste, tutti uguali, che si ripetono lungo tutto lo spazio, separati da tratti in cui le onde si annullano. Poiché l'ampiezza indica la probabilità di trovare la particella, quest'ultima ha la stessa probabilità di trovarsi in ciascun gruppo e non risulta localizzata. Lo stesso accade con tre, dieci o cento onde: prima o poi tornano a rafforzarsi tutte insieme in un'altra regione. Il nuovo rafforzamento cade tanto più lontano quanto più le onde sono numerose e le loro lunghezze d'onda vicine fra loro; scompare del tutto soltanto con onde le cui lunghezze d'onda **variano con continuità** in un certo intervallo. In questo caso il rafforzamento resta limitato a una sola regione, che è quella in cui la particella si trova con alta probabilità[^continuita].

[^continuita]: Ogni onda regolare si estende all'infinito, ma la loro somma no. Quando le lunghezze d'onda variano con continuità, non esiste una distanza dopo la quale le onde tornino tutte in fase. Lontano dal pacchetto, per ogni onda che si trova su una cresta ce n'è sempre un'altra, con una lunghezza d'onda vicinissima, che si trova in una valle: i loro contributi si compensano e la somma tende a zero, anche se ciascuna onda, presa da sola, continua a oscillare con la stessa ampiezza in ogni posizione. È un risultato matematico generale, valido quando le ampiezze delle onde componenti cambiano gradualmente da una lunghezza d'onda all'altra, senza variazioni brusche.

{{< figura 
src="immagini/somma-di-onde.svg" 
width="70%"
alt="Due onde con lunghezze d'onda leggermente diverse, la loro somma, che è intensa al centro e si annulla ai lati, e la somma di molte onde, che forma un pacchetto concentrato in una sola regione"
caption="In alto, due onde con lunghezze d'onda diverse. Sulla prima e sulla terza linea tratteggiata le creste delle due onde coincidono, sulla seconda e sulla quarta la cresta dell'onda A cade sulla valle dell'onda B. La loro somma (A + B) è intensa dove le creste coincidono e si annulla dove una cresta cade su una valle. In basso, la somma di $81$ onde con lunghezze d'onda diverse forma un pacchetto d'onde concentrato in una sola regione: la regione successiva in cui le onde tornano a rafforzarsi tutte insieme cade molto oltre il tratto disegnato. Il pacchetto resta l'unico in tutto lo spazio solo quando le lunghezze d'onda variano con continuità: la somma di $81$ onde è un'approssimazione valida per il tratto disegnato. Crediti: Michele Diodati/Claude" >}}

Per la relazione di de Broglie, un intervallo ampio di lunghezze d'onda corrisponde a un intervallo ampio di quantità di moto possibili: quanto più la particella è localizzata, tanto meno è definita la sua quantità di moto. Nei due casi estremi, una particella localizzata in un punto preciso avrebbe una quantità di moto del tutto indeterminata e una particella con una quantità di moto esattamente determinata avrebbe una posizione del tutto indefinita. Sono due idealizzazioni, che non riguardano nessuna particella reale.

## L'indeterminazione è un limite fisico non aggirabile

Nel microscopio di Heisenberg l'indeterminazione sembra dipendere dallo strumento: dalla spinta che il fotone imprime all'elettrone e dalla lente che cancella la direzione da cui il fotone è arrivato. Nessun accorgimento tecnico, però, permette di aggirare davvero l'indeterminazione, perché, quali che siano le caratteristiche del microscopio, il limite nasce dal **doppio aspetto** della luce. Come onda, il fotone fissa la nitidezza dell'immagine; come particella, trasferisce all'elettrone una quantità di moto che dipende dalla lunghezza d'onda del fotone stesso. Il ragionamento sulle onde va oltre: mostra che il limite esiste già nello stato di una particella prima di qualunque misura. *Una particella non può trovarsi in uno stato in cui la posizione e la quantità di moto siano entrambe definite con precisione, perché un'onda non può essere allo stesso tempo concentrata in una piccola regione e composta da una sola lunghezza d'onda.*

L'indeterminazione non è dunque un disturbo che si aggiunge dall'esterno: è una proprietà di qualunque onda. Le particelle manifestano questa proprietà perché hanno anch'esse un comportamento ondulatorio. Come la luce, anche gli elettroni hanno sia un aspetto corpuscolare sia un aspetto ondulatorio e, a seconda dell'esperimento, prevale l'uno o l'altro[^aspetti]: nel 1927 Clinton Davisson e Lester Germer negli Stati Uniti e, indipendentemente, George Paget Thomson in Gran Bretagna osservarono che un fascio di elettroni diffuso da un cristallo o fatto passare attraverso pellicole sottilissime produce figure di diffrazione come quelle della luce.

[^aspetti]: La rilevazione è sempre corpuscolare, la propagazione sempre ondulatoria. Un elettrone viene sempre rilevato in un punto, come un corpuscolo. Il modo in cui si distribuiscono i punti d'arrivo segue sempre l'onda. Ciò che cambia da un esperimento all'altro è quale dei due aspetti diventa visibile.

I due aspetti compaiono in una versione dell'esperimento della doppia fenditura che Pier Giorgio Merli, Gian Franco Missiroli e Giulio Pozzi [realizzarono](https://doi.org/10.1119/1.10184) a Bologna nel 1974[^piubello]. Gli elettroni venivano inviati uno alla volta, in modo che nell'apparato non ce ne fosse mai più di uno. Ciascun elettrone arrivava sullo schermo in un solo punto, come un corpuscolo. A mano a mano che gli elettroni si accumulavano, però, i punti d'arrivo formavano le frange tipiche dell'interferenza fra due onde, una proveniente da ciascuna fenditura. Gli elettroni non potevano influenzarsi a vicenda, quindi le frange non nascono da un comportamento collettivo: ogni singolo elettrone è descritto da un'onda che passa per entrambe le fenditure e interferisce con se stessa[^fenditura]. È il risultato di quest'interferenza a stabilire la probabilità che l'elettrone arrivi in un punto piuttosto che in un altro. Il carattere corpuscolare si vede nel punto d'arrivo, quello ondulatorio nella probabilità con cui quel punto viene raggiunto[^misura].

[^piubello]: Nel 2002 i lettori della rivista britannica *Physics World* votarono l'esperimento della doppia fenditura con singoli elettroni come «l'esperimento più bello della fisica» di tutti i tempi. Merli, Missiroli e Pozzi lo avevano realizzato quasi trent'anni prima, in una collaborazione fra il Consiglio Nazionale delle Ricerche e l'Università di Bologna.

[^fenditura]: Si può cercare di scoprire da quale fenditura passa ciascun elettrone ponendo un rivelatore accanto alle fenditure. Il rivelatore trova sempre l'elettrone in una sola fenditura, mai in entrambe, e le frange di interferenza scompaiono: i punti d'arrivo si distribuiscono come se gli elettroni fossero corpuscoli passati per l'una o per l'altra. Non serve che qualcuno legga il rivelatore: l'interferenza scompare non appena il percorso viene registrato, anche solo in linea di principio. Con gli elettroni l'effetto fu osservato nel 1998 da un gruppo del Weizmann Institute of Science, in Israele, in un [dispositivo a due percorsi](https://doi.org/10.1038/36057) realizzato in un semiconduttore.

[^misura]: Resta da capire che cosa accade quando l'elettrone colpisce lo schermo. Prima della rilevazione la teoria fornisce soltanto la probabilità che l'elettrone arrivi in ciascun punto; la rilevazione produce invece un dato preciso, un solo punto dello schermo, che però non si può prevedere in anticipo. Da quel momento lo stato dell'elettrone non è più quello di prima: la posizione, che prima della rilevazione era distribuita su un ventaglio di possibilità, è ora determinata con certezza. Ma il principio di indeterminazione resta valido anche dopo la misura: l'elettrone localizzato con precisione dalla rilevazione ha, in quell'istante, una quantità di moto molto incerta. Come avvenga il passaggio da molte possibilità a un solo risultato è una questione ancora aperta, nota come **problema della misura**, alla quale le diverse interpretazioni della meccanica quantistica danno risposte diverse.

{{< figura 
src="immagini/doppia-fenditura.png" 
width="90%"
alt="Esperimento della doppia fenditura con elettroni inviati uno alla volta: a sinistra il pacchetto d'onde che attraversa le due fenditure e la curva di probabilità sullo schermo, a destra lo schermo dopo 12, 300 e 6000 elettroni, con le frange che si formano punto per punto"
caption="**A sinistra**, l'aspetto ondulatorio: l'elettrone in arrivo è rappresentato come un pacchetto d'onde, i cui fronti d'onda sono intensi al centro e svaniscono ai bordi. L'onda attraversa entrambe le fenditure e le due onde che ne escono si sovrappongono, rafforzandosi in alcuni punti dello schermo e annullandosi in altri. La curva viola indica la probabilità che l'elettrone arrivi in ciascun punto. **A destra**, l'aspetto corpuscolare: ogni elettrone arriva in un solo punto. Con pochi elettroni la distribuzione sembra casuale; a mano a mano che gli elettroni si accumulano, i punti d'arrivo formano le frange previste dalla curva di probabilità. Lo schema non è in scala. Crediti: Michele Diodati/Claude" >}}

Il carattere ondulatorio ha anche una conseguenza che contraddice l'esperienza quotidiana: una particella non può mai essere perfettamente **ferma** in un punto preciso. Una particella perfettamente ferma avrebbe una quantità di moto definita con esattezza, pari a zero. Come ogni particella con una quantità di moto esatta, avrebbe quindi una posizione del tutto indeterminata. Una particella confinata in una piccola regione, al contrario, ha sempre una quantità di moto diversa da zero. È l'effetto su cui si fonda la [pressione di degenerazione]({{< relref "/dizionario/pressione-di-degenerazione/" >}}).

## La formulazione esatta del principio

La formula che si trova oggi in ogni manuale non è quella di Heisenberg. È quella che Kennard [ricavò](https://doi.org/10.1007/BF01391200) nell'estate del 1927, nell'ambito della nuova meccanica quantistica. Kennard considerò una particella qualsiasi, per esempio un elettrone, e prese come misura dell'indeterminazione la larghezza delle distribuzioni di probabilità della sua posizione e della sua quantità di moto. Provò che, in qualunque stato della particella, il prodotto delle due larghezze non può scendere sotto un limite fisso. Con le **deviazioni standard**[^deviazione] $\Delta x$ e $\Delta p$ la sua disuguaglianza si scrive:

$$
\Delta x\, \Delta p \geq \frac{\hbar}{2}
$$

[^deviazione]: La **deviazione standard** misura quanto i valori di una grandezza sono sparpagliati attorno al loro valore medio. Per calcolarla si trova prima, per ciascun valore, lo scarto dalla media, cioè di quanto il valore se ne discosta, in più o in meno. Si elevano poi gli scarti al quadrato, se ne calcola la media e si estrae la radice quadrata. Per esempio, con tre misure che valgono $2$, $4$ e $6$, la media è $4$ e gli scarti sono $-2$, $0$ e $+2$. I loro quadrati valgono $4$, $0$ e $4$, con una media di $8/3 \approx 2{,}67$, e la deviazione standard è la radice quadrata di questo numero: $\sqrt{2{,}67} \approx 1{,}63$. Gli scarti si elevano al quadrato perché quelli positivi e quelli negativi, sommati così come sono, si annullerebbero sempre; la radice finale riporta il risultato alla stessa unità di misura dei valori di partenza. Se una grandezza segue la classica distribuzione a campana, circa due valori su tre cadono entro una deviazione standard dalla media.

Il valore minimo $\hbar/2$ si raggiunge soltanto quando entrambe le distribuzioni hanno la forma a campana di una **gaussiana**[^gaussiana]. Il motivo si capisce ripensando al pacchetto d'onde. Ogni variazione brusca nella forma della distribuzione della posizione, come un bordo netto o una seconda gobba, richiede onde con lunghezze d'onda molto diverse e allarga la distribuzione della quantità di moto più del necessario. La gaussiana, invece, non ha bordi netti né gobbe secondarie e, scomposta in onde, dà una distribuzione della quantità di moto che è anch'essa una gaussiana. Per qualunque altra forma il prodotto delle due larghezze è maggiore.

[^gaussiana]: Una **gaussiana** è la curva a campana che descrive, per esempio, la distribuzione degli errori casuali in una serie di misure. Prende il nome dal matematico Carl Friedrich Gauss. Un esempio familiare è il lancio di una moneta. Se la si lancia cento volte e si conta quante volte esce testa, il risultato più probabile è $50$; valori come $45$ o $55$ sono un po' meno frequenti, valori come $30$ o $70$ rarissimi. Ripetendo moltissime volte la serie di cento lanci, i risultati si distribuiscono attorno a $50$ secondo una curva a campana che è, con ottima approssimazione, una gaussiana.

{{< figura 
src="immagini/gaussiane.svg" 
width="80%"
alt="Due coppie di curve gaussiane: in alto una distribuzione della posizione stretta e una della quantità di moto larga, in basso il contrario; in entrambe le righe il prodotto delle due larghezze vale ħ/2"
caption="La relazione di Kennard per una particella descritta da distribuzioni gaussiane. **In alto** la posizione è concentrata in una regione stretta, con $\Delta x$ piccolo, e la distribuzione della quantità di moto è larga, con $\Delta p$ grande; **in basso** accade il contrario. In entrambi i casi il prodotto $\Delta x\,\Delta p$ vale esattamente $\hbar/2$, il minimo consentito dal principio. L'area sotto ciascuna curva è la stessa, perché la probabilità totale vale $1$: una campana più stretta è quindi più alta. Crediti: Michele Diodati/Claude" >}}

Kennard precisò anche il significato della relazione. Le due misure non si possono eseguire con precisione sulla stessa particella, perché **si escludono a vicenda**: le due distribuzioni si ottengono quindi da due serie di esperimenti distinte, condotte su particelle preparate tutte nello stesso modo. In una serie si misura la posizione, nell'altra la quantità di moto. Anche con strumenti ideali, privi di qualunque errore di misura, i risultati variano da una particella all'altra[^perfetto]. Ripetendo le misure molte volte, la frequenza con cui compare ciascun valore riproduce la distribuzione di probabilità prevista dalla teoria: è la larghezza di queste distribuzioni che compare nella relazione. La formula di Kennard dice che non si può preparare una particella in modo che entrambe le serie diano risultati raccolti in una distribuzione stretta: se le posizioni misurate sono molto vicine fra loro, le quantità di moto misurate sono molto disperse, e viceversa. Kennard osservò inoltre che, quando si cerca di misurare la posizione e la quantità di moto nella stessa osservazione, il concetto classico di errore di misura, inteso come scarto fra il valore misurato e il valore vero, perde significato: per due grandezze incompatibili[^incompatibili] non esiste nessuno stato della particella in cui entrambe abbiano un valore vero, cioè definito.

[^perfetto]: Preparare tutte le particelle della serie nello stesso modo affinché si trovino nello stesso stato non garantisce di ottenere lo stesso risultato per tutte. Lo stato, infatti, in generale non assegna alla posizione e alla quantità di moto un valore preciso: fornisce soltanto la probabilità di ottenere ciascun risultato, cioè una distribuzione. Ogni misura estrae a caso un valore da quella distribuzione.

[^incompatibili]: Le grandezze che non si possono definire insieme si chiamano **incompatibili**. Oltre alla posizione e alla quantità di moto lungo la stessa direzione, sono incompatibili, per esempio, le componenti del **momento angolare** di una particella lungo assi diversi: conoscere con precisione il momento angolare attorno a un asse esclude in generale di conoscerlo attorno a un asse perpendicolare. Non tutte le coppie di grandezze, però, sono incompatibili. La relazione di indeterminazione lega la posizione lungo una direzione soltanto alla quantità di moto lungo la stessa direzione. La posizione lungo una direzione e la quantità di moto lungo una direzione perpendicolare si possono quindi definire entrambe con precisione arbitraria: la natura ondulatoria della particella impone il suo prezzo sulle altre due grandezze, cioè sulla posizione lungo la seconda direzione e sulla quantità di moto lungo la prima.

Nel 1929 Robertson [estese](https://doi.org/10.1103/PhysRev.34.163) la disuguaglianza a qualunque coppia di grandezze incompatibili, applicandola in particolare alle componenti del [momento angolare]({{< relref "/dizionario/momento-angolare/" >}}). La sua dimostrazione è quella che si studia ancora oggi.

## Il disturbo introdotto dallo strumento di misura

Nel linguaggio comune il principio viene spesso spiegato come un problema di misura: osservare una particella la disturba e quindi non la si può conoscere del tutto. È la lettura che suggerisce l'argomento del microscopio, ma la relazione di Kennard dice qualcosa di diverso e di più profondo. Riguarda lo stato in cui la particella si trova, prima e indipendentemente da qualunque misura. L'indeterminazione non è una conseguenza esclusiva dell'interazione dell'apparato di misura con la particella, ma fa parte della struttura stessa del mondo fisico: non esiste nessuno stato in cui una particella abbia una posizione e una quantità di moto entrambe definite con esattezza. La meccanica quantistica assegna soltanto **distribuzioni di probabilità** e la distribuzione della posizione e quella della quantità di moto non possono essere strette entrambe[^stretta]. Anzi, più è stretta una delle due, più è larga l'altra, come mostra il grafico di **figura 7**.

[^stretta]: Più è stretta la distribuzione di probabilità, più i valori che si ottengono misurando la grandezza su particelle preparate nello stesso modo sono vicini fra loro.

L'idea di Heisenberg sul disturbo prodotto dalla misura non è però sbagliata. Ha richiesto molto più tempo per essere tradotta in un teorema, perché occorreva definire con precisione che cosa si intende per errore di una misura e per disturbo, quando in generale la grandezza misurata non ha un valore definito prima della misura. Nel 2013 i fisici Paul Busch, Pekka Lahti e Reinhard Werner [dimostrarono](https://doi.org/10.1103/PhysRevLett.111.160405) che anche per le misure vale un limite con la stessa forma e lo stesso valore minimo della relazione di Kennard: il prodotto fra l'imprecisione con cui un apparato misura la posizione di una particella e il disturbo che provoca sulla sua quantità di moto non può essere minore di $\hbar/2$. In altre parole, quanto più un apparato è preciso nel misurare la posizione, tanto più disturba la quantità di moto: *non si possono rendere piccoli a piacere sia l'imprecisione sia il disturbo*. L'imprecisione e il disturbo descrivono le prestazioni dell'apparato nel suo insieme, valutate sul caso peggiore fra tutti gli stati possibili della particella[^bilancia]. Il limite resta valido anche se si cerca di correggere il disturbo sfruttando ciò che si sa del funzionamento dell'apparato. È il significato preciso di un'espressione che Heisenberg aveva usato nel 1927 senza definirla: quella di un **disturbo incontrollabile**. Werner e Terry Farrelly hanno ripercorso in [un articolo del 2019](https://doi.org/10.1007/s10701-019-00265-z) la storia del principio e mostrato che, nell'articolo del 1927, i due significati, il limite sulla preparazione[^preparazione] e quello sulla misura, convivevano senza essere distinti.

[^preparazione]: Il limite sulla preparazione dice che nessuna procedura, per quanto raffinata, può produrre particelle in uno stato in cui posizione e quantità di moto abbiano entrambe distribuzioni strette. È un limite su quali stati possono esistere, prima e indipendentemente da qualunque misura.

[^bilancia]: È lo stesso criterio con cui si giudica una bilancia: se è dichiarata precisa al grammo, deve esserlo per qualunque oggetto entro la sua portata, cioè fino alla massa massima per cui è costruita.

## Energia e tempo

Già nel 1927 Heisenberg discusse una relazione analoga fra l'energia e il tempo, che oggi si scrive:

$$
\Delta E\, \Delta t \gtrsim \hbar
$$

La relazione ha un significato diverso da quella fra posizione e quantità di moto, perché il tempo non è una proprietà della particella come la posizione, ma il parametro che scandisce la sua evoluzione. $\Delta t$ è la durata di uno stato, cioè il tempo per cui lo stato persiste prima di cambiare. La relazione dice che uno stato che dura solo un tempo $\Delta t$ non può avere un'energia definita meglio di circa $\hbar/\Delta t$. È lo stesso ragionamento del pacchetto d'onde, applicato al tempo invece che allo spazio. Un'onda con una sola frequenza si ripete identica senza inizio né fine; un'onda che dura poco è un pacchetto nel tempo e, per costruirla, servono frequenze diverse, in un intervallo tanto più ampio quanto più la durata è breve. Un'onda che dura a lungo e compie molte oscillazioni contiene invece frequenze così vicine fra loro da sembrare una sola. Il suono offre un esempio familiare: una nota tenuta a lungo ha un'altezza precisa, mentre uno schiocco, che dura pochissimo, contiene così tante frequenze diverse da non avere un'altezza definita. Le onde che descrivono le particelle seguono la stessa regola. Per la relazione $E = h\nu$, che lega la frequenza all'energia, un intervallo di frequenze è anche un intervallo di energie: uno stato che dura un tempo limitato non ha un'energia definita con esattezza, e l'incertezza sull'energia è tanto maggiore quanto più breve è la durata dello stato.

In astrofisica la conseguenza più importante riguarda le [righe spettrali]({{< relref "/dizionario/spettroscopia/" >}})[^righe]. In un atomo eccitato, un elettrone si trova in un livello di energia più alto del normale, ma non vi permane per sempre: in un istante casuale scende a un livello inferiore, non necessariamente quello di partenza, emettendo un fotone. Osservando moltissimi atomi, si ricava il tempo medio $\tau$ di permanenza nello stato eccitato, detto **vita media**, che è una caratteristica del livello. Poiché il livello superiore dura un tempo limitato, la sua energia non è definita con esattezza. Ha un valore centrale, fissato dalla struttura dell'atomo, e un'incertezza attorno a esso, che la vita media permette di calcolare: i fotoni emessi da moltissimi atomi che compiono lo stesso salto fra due livelli non hanno quindi tutti la stessa [frequenza]({{< relref "/dizionario/frequenza/" >}}), cioè la stessa energia, e, raccolti insieme, formano il profilo della riga. L'intervallo di energie del livello superiore, misurato a metà altezza della sua distribuzione, si chiama **larghezza del livello**, si indica con $\Gamma$ e vale esattamente:

$$
\Gamma = \frac{\hbar}{\tau}
$$

Quando il livello di arrivo è stabile, come lo stato fondamentale, tutta l'incertezza viene dal livello superiore e la larghezza della riga in energia coincide con $\Gamma$. La larghezza della riga in frequenza è quindi:

$$
\Delta \nu = \frac{\Gamma}{h} = \frac{\hbar}{h\tau}= \frac{h/2\pi}{h\tau}= \frac{1}{2\pi\tau}
$$

È la **larghezza naturale** della riga, la larghezza minima che una riga può avere. Nelle stelle le righe osservate sono molto più larghe, perché vi si sommano gli effetti del moto termico degli atomi e degli urti fra le particelle, ma nessun effetto può renderle più strette di così.

[^righe]: Una **riga spettrale** è una frequenza, o una lunghezza d'onda, alla quale un gas emette o assorbe radiazione molto più che alle frequenze vicine. Quando la luce viene separata nei suoi colori, come fa un prisma con la luce del Sole, la riga appare come una sottile striscia luminosa, se è una riga di emissione, o scura, se è una riga di assorbimento. Ogni riga nasce dal salto di un elettrone fra due livelli di energia di un atomo: il fotone emesso o assorbito ha un'energia, e quindi una frequenza, pari alla differenza fra i due livelli. Una riga non è mai infinitamente sottile. Il suo **profilo** è il grafico che mostra come varia l'intensità della radiazione in funzione della frequenza, attorno al valore centrale. La larghezza del profilo si misura di solito a metà della sua altezza massima.

## Esempi numerici

### Un granello di polvere e un elettrone

Il principio di indeterminazione vale per qualunque corpo, ma i suoi effetti sono rilevanti solo nel mondo delle particelle. Supponiamo di conoscere la posizione di un oggetto con una precisione di un micrometro, cioè $\Delta x = 10^{-6}\,\text{m}$. L'indeterminazione minima sulla quantità di moto è:

$$
\Delta p = \frac{\hbar}{2\,\Delta x} = \frac{1{,}0546 \times 10^{-34}\,\text{J\,s}}{2 \times 10^{-6}\,\text{m}} \approx 5{,}27 \times 10^{-29}\,\text{kg\,m/s}
$$

Per passare all'indeterminazione sulla velocità basta dividere per la massa, poiché $p = mv$. Un granello di polvere sferico di un micrometro di diametro, con una densità di $2\,000\,\text{kg/m}^3$, ha una massa di circa $1{,}05 \times 10^{-15}\,\text{kg}$:

$$
\Delta v = \frac{\Delta p}{m} = \frac{5{,}27 \times 10^{-29}\,\text{kg\,m/s}}{1{,}05 \times 10^{-15}\,\text{kg}} \approx 5{,}0 \times 10^{-14}\,\text{m/s}
$$

A una velocità pari a questa incertezza, il granello impiegherebbe più di seicentomila anni per percorrere un metro: nessuno strumento potrebbe accorgersi di un moto simile. Per un elettrone, la cui massa è $9{,}109 \times 10^{-31}\,\text{kg}$, lo stesso calcolo dà:

$$
\Delta v = \frac{5{,}27 \times 10^{-29}\,\text{kg\,m/s}}{9{,}109 \times 10^{-31}\,\text{kg}} \approx 58\,\text{m/s}
$$

cioè più di duecento chilometri orari. La differenza dipende solo dalla massa. A parità di indeterminazione sulla posizione, l'indeterminazione sulla velocità è inversamente proporzionale alla massa: l'elettrone, circa un milione di miliardi di volte più leggero del granello, ha un'indeterminazione sulla velocità enormemente maggiore. Lo stesso legame vale nel verso opposto: se gli effetti dell'indeterminazione sono già impercettibili per un granello di polvere troppo piccolo per essere visto a occhio nudo, per gli oggetti di dimensioni ordinarie, molto più massicci, sono del tutto trascurabili.

### Le dimensioni dell'atomo di idrogeno

Il principio di indeterminazione spiega anche perché l'elettrone di un atomo di idrogeno non cade sul protone, che lo attrae con la sua carica elettrica. Se l'elettrone fosse confinato in una sfera di raggio $r$ centrata sul protone, l'indeterminazione sulla sua posizione sarebbe dell'ordine di $r$ e, per la relazione di Kennard, quella sulla sua quantità di moto sarebbe almeno dell'ordine di $\hbar/r$ (il fattore $2$ della relazione si può trascurare, perché qui conta solo l'ordine di grandezza). 

L'elettrone resta legato al protone e non si allontana in nessuna direzione, quindi la sua quantità di moto, che ha una direzione, è in media nulla: i valori diretti in un verso compensano quelli diretti nel verso opposto. Questo però non significa che l'elettrone sia fermo: la quantità di moto è distribuita attorno allo zero con una larghezza dell'ordine di $\hbar/r$, quindi anche i valori più frequenti, senza tener conto della direzione, sono dell'ordine di $\hbar/r$. Oltre a una quantità di moto, l'elettrone possiede un'energia cinetica, che cresce quando la regione si restringe e si oppone all'attrazione del protone. Per capire fino a che punto l'elettrone si può avvicinare al protone bisogna esprimere in funzione del raggio $r$ sia l'energia cinetica sia l'energia dovuta all'attrazione elettrica, e poi sommarle. 

La formula dell'energia cinetica è $E_c = \frac{1}{2}m_e v^2$, in cui $m_e$ è la massa dell'elettrone e $v$ la sua velocità. Poiché la quantità di moto è $p = m_e v$, ne consegue che $v = p/m_e$. L'energia cinetica si può dunque scrivere anche come $E_c = \frac{1}{2}m_e\,(p/m_e)^2 = p^2/2m_e$. Dato che i valori tipici della quantità di moto dell'elettrone sono dell'ordine di $\hbar/r$, sostituendo $p \approx \hbar/r$ si ottiene:

$$
E_c \approx \frac{\hbar^2}{2 m_e r^2}
$$

Più l'elettrone si avvicina al protone, più è legato a esso da un'energia elettrica sempre maggiore, che vale $-k/r$[^energiaelettrica] e si esprime con numeri negativi sempre più grandi in valore assoluto. Al tempo stesso, però, cresce l'energia cinetica dell'elettrone. L'energia totale, somma delle due, è una funzione del raggio $r$, cioè cambia al variare di $r$, e per questo si indica con $E(r)$:

$$
E(r) \approx \underbrace{\frac{\hbar^2}{2 m_e r^2}}_{\text{energia cinetica}} + \underbrace{\left(-\frac{k}{r}\right)}_{\text{energia elettrica}}
$$

dove $k = e^2/4\pi\varepsilon_0$ è una costante che riassume l'intensità della forza elettrica fra elettrone e protone[^costantek]. Il primo termine cresce rapidamente quando $r$ diminuisce, il secondo cresce più lentamente in valore assoluto. Lontano dal protone prevale l'energia elettrica e, quando l'elettrone si avvicina, l'energia totale scende. Vicino al protone prevale invece l'energia cinetica e, se l'elettrone si avvicina ancora, l'energia totale torna a salire. Fra queste due situazioni esiste un raggio per cui l'energia è minima, come mostra il pannello di sinistra della figura seguente. Un sistema fisico tende a portarsi proprio nello stato di minore energia ed è questa tendenza, insieme agli effetti dell'indeterminazione, a fissare il raggio e, perciò, le dimensioni dell'atomo.

{{< figura 
src="immagini/energia-idrogeno.svg" 
width="90%"
alt="A sinistra, l'energia cinetica, l'energia elettrica e l'energia totale dell'elettrone di un atomo di idrogeno in funzione del raggio r, con il minimo dell'energia totale a -13,6 elettronvolt e circa 53 picometri. A destra, la stessa energia in funzione di u uguale a 1 su r: una parabola che attraversa lo zero in due punti e ha il vertice a metà fra i due"
caption="A sinistra, l'energia dell'elettrone di un atomo di idrogeno in funzione del raggio $r$ della regione in cui è confinato. L'energia cinetica cresce rapidamente quando $r$ diminuisce e anche l'energia elettrica, di segno negativo, aumenta in valore assoluto, ma più lentamente. La loro somma, l'energia totale, ha un minimo di $-13{,}6$ elettronvolt a circa $53$ picometri, cioè $5{,}3 \times 10^{-11}$ metri. A destra, la stessa energia in funzione di $u = 1/r$, con i raggi corrispondenti indicati sotto l'asse: la curva diventa una parabola, il cui vertice, a metà fra i due punti in cui attraversa lo zero, corrisponde al minimo del pannello di sinistra. Crediti: Michele Diodati/Claude" >}}

Trovare il punto più basso della curva di sinistra richiederebbe il calcolo differenziale. Si può però usare un artificio che semplifica il problema: invece del raggio, si usa come variabile il suo inverso, $u = 1/r$. Poiché $1/r^2 = u^2$, l'energia diventa:

$$
E = \frac{\hbar^2}{2m_e}\,u^2 - k\,u
$$

È la stessa relazione di prima, scritta in un altro modo: a ogni raggio corrisponde un valore di $u$, e i due pannelli della figura mostrano la stessa energia in funzione dell'una o dell'altra variabile. Con $u$, però, la curva diventa una **parabola**, una curva simmetrica a forma di U, il cui punto più basso, il vertice, cade esattamente a metà fra i due punti in cui la curva attraversa lo zero. Raccogliendo $u$, l'energia si scrive come prodotto di due fattori, $u$ e $(\hbar^2 u/2m_e - k)$. Un prodotto vale zero quando è nullo uno dei fattori: il primo è nullo per $u = 0$; il secondo è nullo quando $\hbar^2 u/2m_e = k$, cioè per $u = 2m_e k/\hbar^2$. Sostituendo questo valore, infatti, si ottiene:

$$
\frac{\hbar^2}{2m_e} \times \frac{2m_e k}{\hbar^2} - k = k - k = 0
$$

Il vertice della parabola cade a metà strada, in $u = m_e k/\hbar^2$. Tornando al raggio, con $r = 1/u$, si ottiene il raggio per cui l'energia è minima:

$$
r = \frac{\hbar^2}{m_e\, k} = \frac{(1{,}0546 \times 10^{-34}\,\text{J\,s})^2}{9{,}109 \times 10^{-31}\,\text{kg} \times 2{,}307 \times 10^{-28}\,\text{J\,m}} \approx 5{,}29 \times 10^{-11}\,\text{m}
$$

[^energiaelettrica]: Per convenzione, l'energia elettrica di due cariche di segno opposto vale zero quando sono infinitamente lontane. Avvicinandole, l'attrazione fra le cariche libera energia, quindi l'energia elettrica scende sotto lo zero e diventa tanto più negativa quanto più le cariche sono vicine. Per separarle di nuovo bisogna fornire energia dall'esterno.

[^costantek]: Nella formula $e \approx 1{,}602 \times 10^{-19}\,\text{C}$ è la carica dell'elettrone e $\varepsilon_0 \approx 8{,}854 \times 10^{-12}\,\text{F/m}$ è la permittività elettrica del vuoto, misurata in farad al metro. Con questi valori, $k \approx 2{,}307 \times 10^{-28}\,\text{J\,m}$.

È il raggio dell'atomo di idrogeno nello stato fondamentale, noto come **raggio di Bohr**. Per calcolare l'energia corrispondente conviene notare che, dalla formula del raggio, si ricava $\hbar^2/m_e = k\,r$. Il termine dell'energia cinetica si semplifica quindi così:

$$
\frac{\hbar^2}{2 m_e r^2} = \frac{k\,r}{2 r^2} = \frac{k}{2r}
$$

cioè, al raggio di Bohr, l'energia cinetica vale esattamente la metà dell'energia elettrica ($-k/r$) in valore assoluto. L'energia totale è allora:

$$
E = \frac{k}{2r} - \frac{k}{r} = -\frac{k}{2r} = -\frac{2{,}307 \times 10^{-28}\,\text{J\,m}}{2 \times 5{,}29 \times 10^{-11}\,\text{m}} \approx -2{,}18 \times 10^{-18}\,\text{J} \approx -13{,}6\,\text{eV}
$$

che è l'energia dello **stato fondamentale**: per strappare l'elettrone all'atomo occorrono $13{,}6$ elettronvolt[^ev]. I due valori coincidono con quelli esatti, che si ricavano dall'equazione di Schrödinger[^schrodinger]. Poiché la stima della quantità di moto come $\hbar/r$ vale solo come ordine di grandezza, stime altrettanto ragionevoli darebbero valori un po' diversi, ma sempre dello stesso ordine. Il ragionamento mostra quindi l'essenziale: è il principio di indeterminazione a impedire all'elettrone di precipitare sul nucleo, mentre le dimensioni degli atomi dipendono dal compromesso fra l'energia cinetica imposta dall'indeterminazione e l'attrazione elettrica del nucleo, che fissa il raggio nello stato di minima energia.

[^ev]: L'**elettronvolt** ($\text{eV}$) è l'energia acquistata da un elettrone accelerato da una differenza di potenziale di un volt. Vale $1{,}602 \times 10^{-19}\,\text{J}$ ed è l'unità di misura più comoda per le energie degli atomi.

[^schrodinger]: L'**equazione di Schrödinger**, formulata dal fisico austriaco Erwin Schrödinger nel 1926, è l'equazione fondamentale della meccanica quantistica: descrive come l'onda associata a una particella si propaga e cambia nel tempo. Per un elettrone legato a un nucleo, le sue soluzioni forniscono i livelli di energia possibili e, per ciascuno, la probabilità di trovare l'elettrone nelle diverse posizioni attorno al nucleo.

### La larghezza naturale della riga Lyman alfa

La riga Lyman alfa, a $121{,}57\,\text{nm}$ nel lontano ultravioletto, è emessa quando l'elettrone dell'atomo di idrogeno passa dal secondo livello allo stato fondamentale. Lo stato fondamentale è stabile, per cui la larghezza della riga dipende solo dalla vita media del livello superiore, che vale $\tau \approx 1{,}596 \times 10^{-9}\,\text{s}$[^nist]. La larghezza naturale in frequenza è:

$$
\Delta\nu = \frac{1}{2\pi\tau} = \frac{1}{2\pi \times 1{,}596 \times 10^{-9}\,\text{s}} \approx 9{,}972 \times 10^{7}\,\text{Hz}
$$

[^nist]: La vita media è l'inverso della probabilità di transizione per unità di tempo, che per questa riga vale $6{,}2649 \times 10^{8}\,\text{s}^{-1}$ secondo i dati spettroscopici del NIST, l'istituto di metrologia degli Stati Uniti.

cioè circa cento megahertz. Per tradurla in lunghezza d'onda si parte dalla relazione $\lambda = c/\nu$, dove $c$ è la velocità della luce nel vuoto. Qui la frequenza della riga vale $c/\lambda \approx 2{,}466 \times 10^{15}\,\text{Hz}$, circa $25$ milioni di volte la larghezza naturale. Quando la variazione di frequenza è così piccola rispetto alla frequenza stessa, la **larghezza relativa** della riga, cioè la sua larghezza divisa per il valore centrale, è la stessa in frequenza e in lunghezza d'onda: $\Delta\lambda/\lambda = \Delta\nu/\nu$. Moltiplicando entrambi i membri per $\lambda$ si ha $\Delta\lambda = \lambda\,\Delta\nu/\nu$. Dalla relazione $\lambda = c/\nu$ si ricava poi $1/\nu = \lambda/c$ e, sostituendo, si ottiene $\Delta\lambda = \lambda \times \Delta\nu \times \lambda/c = \lambda^2\,\Delta\nu/c$, cioè:

$$
\Delta\lambda = \frac{(1{,}2157 \times 10^{-7}\,\text{m})^2 \times 9{,}972 \times 10^{7}\,\text{Hz}}{2{,}998 \times 10^{8}\,\text{m/s}} \approx 4{,}92 \times 10^{-15}\,\text{m}
$$

pari a circa cinque milionesimi di nanometro. È la larghezza minima che la riga può avere, imposta dal principio di indeterminazione: il livello superiore esiste in media per appena $1{,}6$ nanosecondi e, per la relazione fra energia e tempo, la sua energia non può essere definita meglio di così. Il confronto fra le due larghezze relative conferma che sono uguali:

$$
\begin{aligned}
\frac{\Delta\nu}{\nu} &= \frac{9{,}972 \times 10^{7}\,\text{Hz}}{2{,}466 \times 10^{15}\,\text{Hz}} \approx 4{,}04 \times 10^{-8} \\[6pt]
\frac{\Delta\lambda}{\lambda} &= \frac{4{,}92 \times 10^{-15}\,\text{m}}{1{,}2157 \times 10^{-7}\,\text{m}} \approx 4{,}05 \times 10^{-8}
\end{aligned}
$$

La piccola differenza nell'ultima cifra dipende solo dagli arrotondamenti. L'intervallo di energie corrispondente alla larghezza della riga è:

$$
\Gamma = \frac{\hbar}{\tau} = \frac{1{,}0546 \times 10^{-34}\,\text{J\,s}}{1{,}596 \times 10^{-9}\,\text{s}} \approx 6{,}61 \times 10^{-26}\,\text{J} \approx 4{,}1 \times 10^{-7}\,\text{eV}
$$

circa quaranta miliardesimi dell'energia del fotone emesso quando l'elettrone passa dal secondo livello allo stato fondamentale, che vale $10{,}2\,\text{eV}$. È di nuovo la stessa larghezza relativa trovata in frequenza e in lunghezza d'onda:

$$
\frac{\Gamma}{E} = \frac{4{,}12 \times 10^{-7}\,\text{eV}}{10{,}2\,\text{eV}} \approx 4{,}04 \times 10^{-8}
$$

Il motivo è la relazione $E = h\nu$: l'energia è proporzionale alla frequenza, quindi $\Gamma/E = h\,\Delta\nu/(h\,\nu) = \Delta\nu/\nu$, perché la costante di Planck si semplifica.

La larghezza naturale è minuscola anche rispetto agli altri effetti presenti in una stella. In un'atmosfera stellare a $10\,000\,\text{K}$, gli atomi di idrogeno si muovono in tutte le direzioni e l'effetto Doppler[^doppler] sposta la lunghezza d'onda di ciascun fotone di una quantità diversa. La larghezza a metà altezza della riga allargata in questo modo dipende da come sono distribuite le velocità degli atomi lungo la linea di vista. Queste velocità seguono una gaussiana, la cui larghezza a metà altezza è $v = \sqrt{8 \ln 2\; k_B T / m_H}$, dove $k_B$ è la costante di Boltzmann[^boltzmann], $m_H$ la massa dell'atomo di idrogeno e $\ln 2 \approx 0{,}693$ il logaritmo naturale di $2$, un fattore che nasce dal calcolo della larghezza a metà altezza:

$$
v = \sqrt{\frac{8 \times 0{,}693 \times 1{,}381 \times 10^{-23}\,\text{J/K} \times 10^{4}\,\text{K}}{1{,}674 \times 10^{-27}\,\text{kg}}} \approx 2{,}139 \times 10^{4}\,\text{m/s}
$$

e vale:

$$
\Delta\lambda_D = \lambda\, \frac{v}{c} = 1{,}2157 \times 10^{-7}\,\text{m} \times \frac{2{,}139 \times 10^{4}\,\text{m/s}}{2{,}998 \times 10^{8}\,\text{m/s}} \approx 8{,}67 \times 10^{-12}\,\text{m}
$$

[^doppler]: L'**effetto Doppler** è la variazione della lunghezza d'onda di una radiazione dovuta al moto della sorgente lungo la linea di vista: la lunghezza d'onda si accorcia se la sorgente si avvicina e si allunga se si allontana, in proporzione al rapporto fra la velocità della sorgente e quella della luce.

[^boltzmann]: La **costante di Boltzmann** $k_B$ fa da ponte tra la temperatura e l'energia. Si misura in joule diviso kelvin ($\text{J/K}$) e funziona come un fattore di conversione: moltiplicata per una temperatura assoluta, la trasforma in un'energia. Il prodotto $k_B T$ dà l'ordine di grandezza dell'energia cinetica di una particella in un gas alla temperatura $T$. Dal 2019 il suo valore è fissato per definizione in $k_B = 1{,}380649 \times 10^{-23}\,\text{J/K}$.

L'agitazione termica allarga la riga circa $1\,800$ volte più del principio di indeterminazione. La velocità $v$ scala con la radice quadrata della temperatura, quindi anche la larghezza Doppler scala con $\sqrt{T}$: raffreddando il gas, la riga si restringe. Per trovare la temperatura alla quale la larghezza Doppler scende fino a eguagliare quella naturale basta moltiplicare $10\,000\,\text{K}$ per il quadrato del rapporto fra le due larghezze:

$$
T = 10\,000\,\text{K} \times \left(\frac{4{,}92 \times 10^{-15}\,\text{m}}{8{,}67 \times 10^{-12}\,\text{m}}\right)^2 \approx 3{,}2 \times 10^{-3}\,\text{K}
$$

cioè circa tre millesimi di kelvin, una temperatura molto più bassa di quella di qualunque oggetto astronomico, che si raggiunge solo in laboratorio. La larghezza naturale, invece, non dipende dalla temperatura: è il limite di fondo, al di sotto del quale nessuna riga spettrale può scendere.

{{< figura 
src="immagini/lyman-alfa-larghezza.svg" 
width="80%"
alt="In alto, il profilo naturale della riga Lyman alfa, largo circa 100 megahertz; in basso, in scala logaritmica, la larghezza dovuta al moto termico in funzione della temperatura del gas, che vale circa 176 gigahertz a 10 000 kelvin e scende fino alla larghezza naturale solo intorno a tre millesimi di kelvin"
caption="La riga Lyman alfa dell'idrogeno. **In alto**, il profilo dovuto alla sola larghezza naturale, calcolata con la formula $\Delta\nu = 1/(2\pi\tau)$ a partire dalla vita media del livello superiore: circa $100$ megahertz a metà altezza. **In basso**, la larghezza dovuta al moto termico degli atomi (allargamento Doppler) in funzione della temperatura del gas, con entrambi gli assi in scala logaritmica: a $10\,000$ kelvin vale circa $176$ gigahertz, quasi $1800$ volte la larghezza naturale, e la eguaglia solo intorno a tre millesimi di kelvin. Crediti: Michele Diodati/Claude" >}}
