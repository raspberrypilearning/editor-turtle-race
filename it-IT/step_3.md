## Aggiungi una terza tartaruga

Ora alla tua gara serve una terza tartaruga.

**Ciao, Eve! 🐢**

Crea una tartaruga di nome `eve`.

Dai a Eve un [colore](https://www.tcl-lang.org/man/tcl8.5/TkCmd/colors.htm) e una forma, poi spostala sulla linea di partenza sotto Bob.

```python filename="main.py" line_numbers="true" line_number_start="18" line_highlights="18,19,22"
eve = Turtle()
eve.color('yellow')
eve.shape('turtle')
eve.penup()
eve.goto(-160, 40)
eve.pendown()
```

> [!CONSIGLIO]
>
> - la funzione `shape('turtle')` fa sì che la tua tartaruga abbia l'aspetto di una tartaruga.
> - Se vuoi, prova un colore diverso per `eve`.

> [!DEBUG]
>
> - Se stai copiando e incollando, assicurati di aver usato `eve` in ogni riga per questa tartaruga.

## Ora esegui il codice

Esegui il codice e verifica che tre tartarughe siano allineate a sinistra.

![tre tartarughe, rossa, arancione e gialla, allineate a sinistra](images/step_3.png)
