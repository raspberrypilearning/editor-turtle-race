## Prepara la penna per tracciare la pista

Ora imposta la tartaruga che disegnerà la pista da corsa.

**Pronti, partenza, si disegna! ✏️**

Questo avrà semplicemente la forma base di una freccia quando verrà disegnato.

Solleva la penna in modo che non venga tracciata alcuna linea.

Spostati nell'angolo in alto a sinistra del tracciato e fai muovere velocemente la tartaruga.

```python filename="main.py" line_numbers="true" line_number_start="32"
penup()
goto(-140, 140)
speed(10)
```

> [!CONSIGLIO]
>
> - `speed(10)` velocizza il disegno, così non dovrai aspettare.
> - `goto(-140, 140)` sposta il puntatore nell'angolo in alto a sinistra della traccia.

> [!DEBUG]
>
> - Se vedi una riga, assicurati che `penup()` venga prima di `goto()`.

## Ora esegui il codice

Esegui il codice e verifica che il cursore si trovi nella posizione corretta.

![tartarughe mostrate con il cursore pronto a disegnare linee](images/step_5.png)
