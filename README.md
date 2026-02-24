# Prototipo Calcolatore Retribuzione Jet HR

## Cos'è questo progetto
Un calcolatore web creato per il test "Product Builder" di Jet HR. Permette di inserire la Retribuzione Annua Lorda (RAL) e ottenere in tempo reale la retribuzione netta (annuale e mensile), mostrando chiaramente quali trattenute vengono applicate.

## Scelte e Semplificazioni
Per mantenere il calcolatore semplice ma preciso, ho fatto queste assunzioni:
- **Profilo lavoratore:** Impiegato a tempo indeterminato.
- **Luogo di residenza:** Milano (come richiesto). Questo incide sulla stima delle addizionali (regionali e comunali).
- **Agevolazioni:** Nessuna considerata.
- **Mensilità:** Per evitare errori di inserimento, l'utente può scegliere solo tra 12, 13 o 14 mensilità tramite un menu a tendina.

## Come funziona il calcolo
Il sistema applica in sequenza queste regole:
1. **Contributi INPS:** Calcola la quota a carico del dipendente (9,19% sulla RAL).
2. **Imponibile fiscale:** Sottrae i contributi INPS dalla RAL.
3. **IRPEF Lorda:** Applica gli scaglioni percentuali (23%, 33%, 43%) sull'imponibile.
4. **Detrazioni:** Riduce le tasse in base al reddito, azzerando lo sconto per chi guadagna più di 50.000 €.
5. **IRPEF Netta:** Sottrae le detrazioni dall'IRPEF Lorda.
6. **Addizionali (Lombardia e Milano):** Stimate per praticità al 2% sull'imponibile.
7. **Risultato Finale:** Sottrae dall'imponibile le tasse (IRPEF netta e addizionali) per ottenere il netto annuale. Il netto mensile è la semplice divisione per le mensilità selezionate.

## Realizzazione
Il progetto è stato costruito da zero scrivendo direttamente l'interfaccia e la logica di calcolo, in modo da avere il pieno controllo su ogni passaggio e formula. È stato poi pubblicato online per essere testato immediatamente tramite link.

[Link all'app su Vercel](https://jethr-calcolatore-ral.vercel.app/)
