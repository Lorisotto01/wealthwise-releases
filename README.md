# WealthWise

WealthWise è un'applicazione desktop per gestire conti, estratti conto, contanti, investimenti e patrimonio **interamente sul tuo computer**: i dati restano in un file cifrato (AES-256-GCM) sul tuo disco, senza account e senza cloud.

> **WealthWise è ancora in fase di sviluppo.** Puoi usarlo, ma potresti incontrare problemi o comportamenti inattesi.
> Se ti capita, scrivici a **[info@sottolab.it](mailto:info@sottolab.it)** descrivendo il problema: cosa stavi facendo, cosa ti aspettavi e cosa è successo, la versione dell'app (Impostazioni › Informazioni) e la versione di Windows. Non allegare mai la tua cassaforte, esportazioni o estratti conto con dati personali.

Questo repository contiene **solo i pacchetti di installazione** delle versioni pubblicate. Il codice sorgente non è pubblico.

## Scarica

Ultima versione per Windows: **[WealthWise-Setup.exe](https://github.com/Lorisotto01/wealthwise-releases/releases/latest/download/WealthWise-Setup.exe)**

Tutte le versioni e le note di rilascio sono nella pagina [Releases](https://github.com/Lorisotto01/wealthwise-releases/releases).

## Verifica il file scaricato

Accanto a ogni installer c'è il file `.sha256` con la sua impronta. Per controllare che il file non sia stato alterato, in PowerShell:

```powershell
Get-FileHash .\WealthWise-Setup.exe -Algorithm SHA256
```

L'impronta mostrata deve essere uguale a quella contenuta in `WealthWise-Setup.exe.sha256`.

## Avviso di Windows SmartScreen

L'installer non è ancora firmato con un certificato di firma del codice, quindi al primo avvio Windows può mostrare «Windows ha protetto il PC». Dopo aver verificato l'impronta, scegli «Ulteriori informazioni» e poi «Esegui comunque».

## Funzioni incluse

In questa fase tutte le funzioni sono incluse, senza limiti. WealthWise Plus arriverà più avanti: le condizioni saranno pubblicate sul sito prima dell'uscita.

## Segnalazioni

Per segnalare un problema scrivi a [info@sottolab.it](mailto:info@sottolab.it), oppure apri una [issue](https://github.com/Lorisotto01/wealthwise-releases/issues). Indica la versione dell'app e descrivi i passi per riprodurre il problema. Non allegare mai file della tua cassaforte, esportazioni, estratti conto o dati personali.
