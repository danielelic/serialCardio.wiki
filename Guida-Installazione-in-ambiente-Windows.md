# Guida d'installazione di Python e della libreria Numpy su piattaforma Windows per l'acquisizione dei dati dal cardiomonitor Datascope Passport2

In questa guida si vogliono illustrare i passi necessari all'installazione di Python e delle librerie necessarie all'acquisizione dei dati dal cardiomonitor Datascope Passport2 in ambiente Windows.

### Installare Python
La prima cosa da fare è installare Python dalla sezione download del [sito di Python]. Si consgilia di installare la versione 2.7.a, dove a indica il numero relativo all'ultima release disponibile.

### Installare Numpy
Prima di installare la libreria Numpy è necessario assicurarsi di avere all'interno della directory Scripts di Python (C:\Python27\Scripts, ma il percorso può cambiare a seconda del path scelto in fase di installazione del programma) i file .exe di:
  - pip
  - pip2
  - pip2.7
 
Tali file dovrebbero essere automaticamente installati con l'installazione di Python, ma in caso contrario vanno installati.

A questo punto è possibile scaricare la versione della libreria Numpy per ambiente Windows compatibile col proprio sistema da [questo sito]. Il file così scaricato, che avrà un nome simile a "numpy-1.11.3+mkl-cp27-cp27m-win_amd64.whl", deve essere copiato nella directory Scripts di Python (C:\Python27\Scripts).

Aprire il Prompt dei comandi e tramite l'istruzione cd accedere nella directory Scripts di Python:
```sh
cd C:\Python27\Scripts
```
Digitare ora:
```sh
pip2.7.exe install "numpy-1.10.4+mkl-cp27-none-win32.whl"
```
per installare la libreria Numpy.

Ovviamente è necessario digitare il corretto nome del file scaricato se questo differisce per versione e sistema operativo da quello sopra indicato.

### Acquisizione dei dati dal cardiomonitor
Per prima cosa è necessario controllare su quale porta del PC viene letta la seriale andando su Gestione computer->Gestione dispositivi->Porte (COM e LPT)
![Gestione computer](https://image.ibb.co/h8nzqk/Gestione_Computer.png)
e correggere la stringa:
```sh
strPort = '/dev/ttyUSB0'
```
in:
```sh
strPort = 'COMX'
```

Se la seriale presenta un triangolo giallo (Windows 8.1 e Windows 10) per poterla utilizzare sarà necessario installare una versione precedente del driver prolific (versione 3.3.2.105) scaricabile da [questa pagina].
Una volta installato il driver andare su Gestione computer->Gestione dispositivi->Porte (COM e LPT), cliccare col destro su Prolific USB-to-Serial Comm Port(COMX) e selezionare 'Aggiornamento software driver'. Selezionare, quindi, 'Cerca il software driver nel computer', 'Scegli manualmente da un elenco di driver di dispositivi nel computer', selezionare 'Prolific USB-to_Serial Comm Port version 3.3.2.105 model [10/27/2008]' dalla lista e cliccare su 'Avanti'.

Infine per il corretto funzionamento della seriale sarà necessario installare pyserial da terminale digitando dal Prompt dei comandi:
```sh
cd C:\Python27\Scripts
pip2.7.exe install "pyserial"
```

Il file serialCardio.py può essere lanciato dal Prompt dei comandi di Windows, accedendo alla directory dove risiede il file .py con il comando cd dal Prompt dei comandi e digitando il seguente comando da terminale:
```sh
python serialCardio.py
```

### Settaggio delle variabili d'ambiente
Se il Prompt dei comandi non riconosce in automatico il comando "python" è necessario riconfigurare Windows modificando le variabili d'ambiente seguendo i passaggi successivi:
  - Accedere al percorso Pannello di controllo->Sistema->Impostazioni di sistema avanzate;
  - Cliccare il tasto "Variabili d'ambiente"
  - Selezionare dalla finestra "Variabili di Sistema" la variabile "Path" e premere il tasto "Modifica";
  - Nella nuova schermata aggiungere al path già presente il percorso della directory di Python appena installata preceduto da punto e virgola (nel nostro caso ;C:\Python27\Scripts) e quindi premere "ok" su tutte le finestre.

   [sito di Python]: <http://www.python.it/>
   [questo sito]: <http://www.lfd.uci.edu/~gohlke/pythonlibs/>
   [questa pagina]: <http://wp.brodzinski.net/hardware/fake-pl2303-how-to-install/>
