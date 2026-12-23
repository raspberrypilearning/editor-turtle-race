## Inizia la gara

Fai avanzare le tartarughe di una quantità casuale a ogni turno.

**Lasciale correre! 🐢🐢🐢🐢**

Use un ciclo per compiere 100 giri.

Ad ogni turno, muovi ogni tartaruga in avanti di un numero casuale di passi.

```python filename="main.py" line_numbers="true" line_number_start="47"
for turn in range(100):
    ada.forward(randint(1,5))
    bob.forward(randint(1,5))
    eve.forward(randint(1,5))
    kai.forward(randint(1,5))
```

> [!CONSIGLIO]
>
> - `randint(1,5)` seleziona un numero casuale da 1 a 5.
> - Numeri più grandi fanno muovere la tartaruga più lontano a ogni turno.

> [!DEBUG]
>
> - Se riscontri un errore, verifica di aver scritto `randint(1,5)` tra parentesi e con una virgola.

## Ora esegui il codice

Esegui il codice e verifica che le tartarughe comincino a muoversi sulla pista.

![quattro tartarughe che corrono attraverso le linee colorate della corsia](images/step_8.png)
