## Disegna i segnali di pista

Aggiungi i marcatori di gara sotto ogni numero.

**Crea la pista! 🏁**

All'interno del ciclo, fai girare la tartaruga-freccia e traccia una linea verso il basso per ogni indicatore.

Poi riportala in alto, volgila di nuovo in avanti e scrivi il numero successivo.

```python filename="main.py" line_numbers="true" line_number_start="36" line_highlights="38-44"
for step in range(12):
    right(90)
    forward(10)
    pendown()
    forward(150)
    penup()
    backward(160)
    left(90)
    write(step, align = 'center')
    forward(20)
```

> [!CONSIGLIO]
>
> - La funzione `pendown()` avvia il disegno dei marcatori di corsia.
> - La funzione `penup()` solleva la penna in modo da poterla muovere senza disegnare.

> [!DEBUG]
>
> - Se le tue linee vanno nella direzione sbagliata, controlla le svolte `right(90)` e `left(90)`.

## Ora esegui il codice

Esegui il codice e verifica che le linee verticali delle corsie vengano disegnate sotto i numeri.

![numeri da 0 a 11 con linee verticali di corsia e tartarughe a sinistra](images/step_7.png)
