## Metodi
### Aggiungi Foto
Aggiungi un frame dello scontrino alla queue per l'elaborazione.
```
void addFrame(Bitmap bitmap);
```

### Ritorno informazioni estratte
```
void getResults(OnOcrResultReadyListener resultCallback);
```

### Richiedi elaborazione risultati
```
void startAnalysis(OcrResult result);
```

### Ritorno scontrino
```
void startAnalysis(OcrResult result);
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