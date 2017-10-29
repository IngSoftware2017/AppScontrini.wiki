## Metodi
### Aggiungi Foto
Aggiungi un frame dello scontrino alla queue per l'elaborazione.
```
void addImage(Bitmap bitmap);
```

### Ritorno informazioni estratte
Dopo questa chiamata, la queue interna viene svuotata.
```
void getResults(OnOcrResultReadyListener resultCallback);
```

### Richiedi scontrino
Ottieni scontrino a partire dai dati contenuti in OcrResults.
```
void getTicket(OcrResult result, OnTicketReadyListener ticketCallback);
```


## Interfacce
### Callback per ottenere le informazioni estratte
```
public interface OnOcrResultReadyListener
{
    void onOcrResultReady(OcrResult result);
}
```

### Callback per ottenere lo scontrino
```
public interface OnTicketReadyListener
{
    void onTicketReady(Ticket ticket);
}
```