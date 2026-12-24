# WealthWise

WealthWise è un'applicazione desktop per gestire conti, estratti conto, contanti, investimenti e patrimonio **interamente sul tuo computer**: i dati restano in un file cifrato (AES-256-GCM) sul tuo disco, senza account e senza cloud.

Questo repository contiene **solo i pacchetti di installazione** delle versioni pubblicate. Il codice sorgente non è pubblico.

## Scarica

Ultima versione per Windows: **[WealthWise-Setup.msi](https://github.com/Lorisotto01/wealthwise-releases/releases/latest/download/WealthWise-Setup.msi)**

Tutte le versioni e le note di rilascio sono nella pagina [Releases](https://github.com/Lorisotto01/wealthwise-releases/releases).

## Verifica il file scaricato

Accanto a ogni installer c'è il file `.sha256` con la sua impronta. Per controllare che il file non sia stato alterato, in PowerShell:

```powershell
Get-FileHash .\WealthWise-Setup.msi -Algorithm SHA256
```

L'impronta mostrata deve essere uguale a quella contenuta in `WealthWise-Setup.msi.sha256`.

## Avviso di Windows SmartScreen

L'installer non è ancora firmato con un certificato di firma del codice, quindi al primo avvio Windows può mostrare «Windows ha protetto il PC». Dopo aver verificato l'impronta, scegli «Ulteriori informazioni» e poi «Esegui comunque».

## Versione gratuita e Plus

La versione gratuita gestisce fino a 3 conti e 20 titoli. WealthWise Plus sblocca l'assistente Wisy, le Previsioni e il Futuro con una chiave di licenza che si inserisce nell'app, in Impostazioni › Piano, e funziona senza connessione.

## Segnalazioni

Per problemi con il download o l'installazione apri una [issue](https://github.com/Lorisotto01/wealthwise-releases/issues). Non allegare mai file della tua cassaforte, esportazioni o dati personali.
