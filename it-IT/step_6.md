## Numera la pista

Aggiungi dei marcatori numerici lungo la parte superiore della pista.

**Conta i passi! 🔢**

Utilizza un ciclo per scrivere i numeri da `0` a `11`.

Dopo aver scritto ogni numero, spostati alla posizione successiva.

```python filename="main.py" line_numbers="true" line_number_start="36"
for step in range(12):
    write(step, align = 'center')
    forward(20)
```

> [!CONSIGLIO]
>
> - `range(12)` restituisce i numeri da `0` a `11`.
> - la funzione `write(step)` stampa il numero sullo schermo.

> [!DEBUG]
>
> - Se tutti i numeri sono uno sopra l'altro, controlla che `forward(20)` sia all'interno del ciclo.

## Ora esegui il codice

Esegui il codice e verifica che la linea dei numeri rimanga in alto e che le tartarughe siano ancora allineate a sinistra.

![una piccola freccia in alto a sinistra con le tartarughe allineate a sinistra](images/step_6.png)
