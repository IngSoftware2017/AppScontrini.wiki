Struttura contenente i dati relativi ad un singolo scontrino.
[Codice](ing_sw/common/Ticket.java)

## Campi
### ID
Identificatore.  
NB: non modificare al di fuori della classe che implementa IDatabase.
```
public int ID;
```

### fileURI
URI associato alla foto dello scontrino (puo' essere un percorso locale o remoto).
```
public URI getFileURI;
```

### title
Titolo dello scontrino.
```
public String title;
```

### date
Data dello scontrino.
```
public Date date;
```

### amount
Importo dello scontrino.
```
public BigDecimal amount;
```

## Collaboratori
* Riccardo Zaglia