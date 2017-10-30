## Principio di funzionamento
Questo componente utilizza un thread interno per processare le foto ed estrarre le informazioni.  
Quando viene chiamato addFrame(frame), il frame viene inserito in una queue da cui il thread interno estrarra' per l'elaborazione.  
Il thread interno, in modo asincrono, elabora i frame non appena vengono aggiunti alla queue.  
Per ottenere le informazioni estratte dall'ocr senza far aspettare il metodo chiamante, getOcrResult accetta un callback che (al momento oppurtuno) verra' chiamato dal thread interno per eseguire il codice del componente chiamante (ad esempio per salvare le info o mostrarle a schermo).  
Tutti i metodi ritornano appena possibile senza bloccare il metodo chiamante.  
**NB per il componente UI:** per modificare la UI al di fuori del thread principale, si deve usare il metodo post della classe View. Es:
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
```
void addFrame(@NonNull Bitmap frame);
```

### Ritorno informazioni estratte
Ottieni l'oggetto OcrResult a partire da tutti i frame aggiunti precedentemente a questa chiamata e sucessivi all'ultima chiamata di getResults.
Dopo questa chiamata, la queue interna viene svuotata.
```
void getOcrResult(@NonNull OnOcrResultReadyListener resultCallback);
```

### Richiedi scontrino
Ottieni scontrino a partire dai dati contenuti in OcrResults.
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