# Piano alimentare

Planner settimanale costruito sul piano della nutrizionista: genera il menù rispettando porzioni e frequenze, e prepara la lista della spesa ordinata per reparti.

Una sola pagina (`index.html`), senza dipendenze da installare.

## Cosa fa

- **Menù**: genera la settimana con le ricette del ricettario, gli abbinamenti dello schema e qualche idea in linea con il piano. I piatti si scambiano trascinandoli; ogni pasto mostra primo, secondo e verdura con grammi e pezzi.
- **Pranzi in mensa**: i pranzi segnati in mensa non entrano nella spesa.
- **Spesa**: la lista nasce dai piatti scelti, per 1 o 2 settimane, nell'ordine dei reparti del supermercato.
- **Ricette** e **Il piano**: la raccolta dei piatti e il riepilogo di porzioni e frequenze.

## Dati

Tutto viene salvato nel browser del dispositivo (localStorage): ogni telefono ha il suo menù e le sue spunte, e i dati non si sincronizzano tra dispositivi. Al primo avvio la pagina parte dal menù delle settimane del 7 e del 14 dicembre 2026.

## Pubblicazione

GitHub Pages, dal ramo `main`, cartella principale.
