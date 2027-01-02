## Aggiungi una tartaruga

Crea la tua prima tartaruga da corsa e posizionala sulla linea di partenza.

**Dai il benvenuto ad Ada! 🐢**

Inizia aggiungendo una tartaruga allo schermo.

Puoi chiamarla come vuoi. Qui si chiama `ada`.

Questa tartaruga acquisisce un colore e una forma, poi si sposta nella sua posizione di partenza sulla pista.

```python filename="main.py" line_numbers="true" line_number_start="4" line_highlights="4-9"
ada = Turtle()
ada.color('red')
ada.shape('turtle')
ada.penup()
ada.goto(-160, 100)
ada.pendown()
```

> [!CONSIGLIO]
>
> - Puoi cambiare il colore della tartaruga a tuo piacimento.
> - La funzione `goto`  imposta la posizione sugli assi `x` e `y` della tartaruga sullo schermo.

> [!DEBUG]
>
> - Assicurati di racchiudere il colore tra virgolette: `'red'`

## Ora esegui il codice

Esegui il codice e assicurati che una tartaruga compaia sul lato sinistro dello schermo.

![una tartaruga rossa sul lato sinistro dello schermo](images/step_1.png)
