## Aggiungi la quarta tartaruga

Ogni gara richiede una formazione completa.

**Saluta Kai! 🐢**

Crea una tartaruga di nome `kai`.

Imposta il colore e la forma, quindi sposta Kai nell'ultima posizione di partenza.

```python filename="main.py" line_numbers="true" line_number_start="25" line_highlights="25,26,29"
kai = Turtle()
kai.color('green')
kai.shape('turtle')
kai.penup()
kai.goto(-160, 10)
kai.pendown()
```

> [!CONSIGLIO]
>
> - Dai a `kai` un colore che risalti con gli altri.
> - Ogni tartaruga si posiziona su un asse y diverso, in modo che non si sovrappongano.

> [!DEBUG]
>
> - Verifica che `goto(-160, 10)` utilizzi una virgola tra x e y.

## Ora esegui il codice

Esegui il codice e verifica che quattro tartarughe siano allineate a sinistra.

![quattro tartarughe, rossa, arancione, gialla e verde, allineate a sinistra](images/step_4.png)
