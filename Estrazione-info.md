## Principio di funzionamento
Questo componente utilizza un thread interno per processare le foto ed estrarre le informazioni.  
Quando viene chiamato `addFrame(frame)`, il frame viene inserito in una queue, che verra' estratto ed elaborato dal thread interno il prima possibile.  
`getOcrResult` informa il thread interno che deve generare le informazioni ocr, in piu' accetta un callback che (al momento oppurtuno) verra' chiamato dal thread interno per eseguire il codice del componente chiamante (ad esempio per salvare le info o mostrarle a schermo).  
Tutti i metodi ritornano appena possibile senza bloccare il metodo chiamante.  
**NB per il componente UI:** per modificare la UI al di fuori del thread principale, si deve usare il metodo `post` della classe `View`. Es:
```
textView.post(new Runnable() {
    public void run()
    {
        textView.setText(yourText);
    } 
}
```
## Metodi
### Aggiungi Foto
Aggiungi un frame dello scontrino alla queue per l'elaborazione.  
**Precondizioni:** `frame` deve essere una `Bitmap` non nulla almeno 1x1 pixel.  
**Postcondizioni:** nessuna.
```
void addFrame(@NonNull Bitmap frame);
```

### Ritorno informazioni estratte
Ottieni l'oggetto [[OcrResult]] a partire da tutti i frame aggiunti precedentemente a questa chiamata e sucessivi all'ultima chiamata di `getOcrResults`.  
**Precondizioni:** `resultCallback` non deve essere null.  
**Postcondizioni:** il parametro `result` di `OnOcrResultReadyListener.onOcrResultReady` non e' null e `result.blockList` non e' null.
```
void getOcrResult(@NonNull OnOcrResultReadyListener resultCallback);
```

### Richiedi scontrino
Ottieni un [[Ticket]] a partire dai dati contenuti in `result`.  
**Precondizioni:** `result`, `ticketCallback` non devono essere null.  
**Postcondizioni:** il parametro `ticket` di `OnTicketReadyListener.onTicketReady` non e' null e di `ticket`:  
    * `ID` = 0, `fileURI` e' null.
    * `title, date, amount` possono essere null.
```
void getTicket(@NonNull OcrResult result, @NonNull OnTicketReadyListener ticketCallback);
```


## Interfacce
### Callback per ottenere le informazioni estratte
```
public interface OnOcrResultReadyListener
{
    void onOcrResultReady(@NonNull OcrResult result);
}
```

### Callback per ottenere lo scontrino
```
public interface OnTicketReadyListener
{
    void onTicketReady(@NonNull Ticket ticket);
}
```

### Condizioni componente
**Precondizioni:** chiamate metodi nell'ordine: n volte `addFrame` (n>=1), `getOcrResult`.
**Postcondizioni:** del `OnOcrResultReadyListener`, viene chiamato il metodo `onOcrResultReady` (dopo un tempo non precisato).