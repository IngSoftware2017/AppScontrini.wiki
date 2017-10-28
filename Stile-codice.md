## Nomenclatura
### Casing
* Spazio di nomi (namespace) e pacchetto: dot.case
* Classi: PascalCase
* Metodi: camelCase
* Campi (variabili di istanza): camelCase
* Elementi interfaccia: underscore_lowercase
* Costanti: UNDERSCORE_UPPERCASE
* (Chiavi: <code>MY_SETTING_<b>KEY</b> = "my <b>_s</b>etting";</code>) facoltativo

### Altre regole
* Usare acronimi e abbreviazioni solo se il significato del nome resta comprensibile 

## Commenti
* Nel commento javadoc, aggiungere il tag `@author` con i nomi di chi ha contribuito al singolo metodo/classe.

## Allineamento
* Mantenere il codice allineato e indentato in modo da essere leggibile.
* Usare 4 spazi al posto delle tabulazioni per l'indentazione.
* Inserire parentesi graffa aperta a capo.
* Se la chiamata a un metodo o la sua firma risulta troppo lunga, inserire un argomento per riga.

## Altre regole
* Usare solo caratteri ASCII nel codice (usare apostrofo per gli accenti).

## Regole facoltative
* Ogni nome di variabile deve contenere qualche informazione sulla stessa.
* Se il nome della variabile non dà abbastanza informazioni, commentare una breve spiegazione
* Eliminare parti ridondanti dai nomi, es: <code>myEngine.start<strike>Engine</strike>();</code>
* Evitare metodi/classi troppo corpose, suddividendoli piuttosto in funzioni più piccole e mirate
* All’interno delle classi lambda di java e nelle classi interne, sui riferimenti a metodi e campi appartenenti alla classe padre, specificare la classe padre. Es:
<pre lang="java">
Class MyClass
{
    String myVar;

    void myMethod()
    {
        setEventListener(new Event {
            onEvent()
            {
                MyClass.this.myVar = "hello";
            }
        });
    }
}
</pre>