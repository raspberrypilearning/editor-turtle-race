## Aggiungi un'altra tartaruga

Aggiungi alla tua corsa una seconda tartaruga velocissima.

**Dai il benvenuto a Bob! 🐢**

Crea una nuova tartaruga chiamata `bob`.

Imposta il colore e la forma di Bob, poi spostalo nella posizione di partenza successiva.

Bob è quasi identico ad Ada. Cambiano solo il colore e la posizione. Vengono evidenziate le frasi più significative che rendono Bob diverso dagli altri.

```python filename="main.py" line_numbers="true" line_number_start="11" line_highlights="11,12,15"
bob = Turtle()
bob.color('orange')
bob.shape('turtle')
bob.penup()
bob.goto(-160, 70)
bob.pendown()
```

> [!CONSIGLIO]
>
> - Puoi scegliere qualsiasi nome di colore tu voglia per `bob`.
> - La funzione "penup()" impedisce alla tartaruga di disegnare una linea mentre si muove.

> [!DEBUG]
>
> - Verifica che `bob` abbia un colore tra virgolette, come `'orange'`.

## Ora esegui il codice

Esegui il codice e verifica che due tartarughe siano allineate a sinistra, una sopra l'altra.

![due tartarughe, una rossa e una arancione, allineate a sinistra](images/step_2.png)
