# Stalla digitale: razioni personalizzate per vacche da latte

Progetto STEAM 2026. Ogni vacca porta un tag RFID: quando si avvicina alla mangiatoia, un Raspberry Pi la riconosce, calcola la sua razione giornaliera con un modello di machine learning e comanda ad Arduino il motore che eroga il foraggio. Un'applicazione desktop permette di gestire l'anagrafica dei capi, vedere la dieta consigliata e consultare lo storico dei pasti.

## Come funziona

```
Tag RFID ──> lettore MFRC522 ──> Raspberry Pi ──────────────> Arduino ──> motore mangiatoia
                                   │  vacche.csv (dati del capo)       (numero di giri)
                                   │  modello_vacche.pkl (razione)
                                   └─ registro_pasti.csv (pasti erogati)
```

1. Il lettore RFID legge l'identificativo del tag.
2. Il programma cerca la vacca in `vacche.csv`. Se non esiste, o se ha già mangiato oggi (`registro_pasti.csv`), si ferma.
3. Il modello stima i kg dei 10 ingredienti della dieta, divisi in foraggi e concentrati.
4. I kg di foraggio diventano giri del motore (0,225 kg per giro) e il valore viene inviato ad Arduino sulla seriale.
5. Il pasto viene salvato nel registro con data, kg di foraggi e kg di concentrati.

Letture ripetute dello stesso tag entro 10 secondi vengono ignorate.

## Il modello

`modello_vacche.pkl` è un `RandomForestRegressor` di scikit-learn (salvato con la versione 1.6.1). Riceve 13 parametri del capo e restituisce 10 valori in kg/giorno.

| Ingresso (colonne di `vacche.csv`) | Significato |
|---|---|
| `Peso_Corporeo_kg` | Peso vivo |
| `BCS` | Body Condition Score (1–5) |
| `DIM_Giorni_Lattazione` | Giorni dall'inizio della lattazione |
| `Parita` | Numero di parti |
| `Giorni_Gravidanza` | Giorni di gravidanza (0 se non gravida) |
| `Produzione_Latte_kg` | Latte prodotto al giorno |
| `Grasso_perc`, `Proteine_perc` | Grasso e proteine del latte (%) |
| `SCC` | Cellule somatiche (cellule/ml) |
| `Ruminazione_min` | Minuti di ruminazione al giorno |
| `pH_Ruminale` | pH del rumine |
| `BHB_mmol_L` | Beta-idrossibutirrato nel sangue |
| `Manure_Score` | Punteggio delle feci |

| Uscita | Ingredienti |
|---|---|
| Foraggi | Erba medica, insilato d'erba, fieno di 1°, 2° e 3° taglio |
| Concentrati | Mais, orzo, soia, crusca, mangimi vari |

## File del progetto

| File | Cosa fa |
|---|---|
| `nuova_gui.py` | **Applicazione principale.** Dashboard Tkinter con una scheda per ogni vacca, dettagli, aggiunta e modifica dei capi, dieta consigliata, gestione del registro pasti e avvio/arresto della mangiatoia automatica in un thread separato. Senza hardware gira in modalità simulazione. |
| `dieta.py` | `calcola_razioni(dati_vacca)`: carica il modello e restituisce i 10 ingredienti in kg. |
| `comandoGiri.py` | Versione a riga di comando della mangiatoia, da eseguire sul Raspberry Pi senza interfaccia. |
| `gui_vacche.py` | Prima versione dell'interfaccia, con il pulsante per il modello 3D. |
| `models/viewer.html`, `models/cow.glb` | Visualizzatore 3D della vacca nel browser (Three.js da CDN, serve internet). |
| `vacche.csv` | Anagrafica dei capi: `id` del tag, `name`, `image`, `model` e i 13 parametri del modello. |
| `registro_pasti.csv` | Storico dei pasti: `id,data,foraggi_kg,concentrati_kg`. |
| `immagini/` | Foto dei capi mostrate nelle schede. |
| `test.py`, `trova.py` | Script di prova del modello (vedi "Problemi noti"). |
| `start.sh` | Avvio rapido sul Raspberry Pi. |

## Hardware

- Raspberry Pi con Raspberry Pi OS
- Lettore RFID MFRC522 collegato in SPI (abilitare SPI con `sudo raspi-config`)
- Tag RFID, uno per vacca: l'UID del tag è l'`id` in `vacche.csv`
- Arduino collegato via USB (porta `/dev/ttyACM0`, 9600 baud) che riceve una riga di testo con il numero di giri, ad esempio `13.07`, e muove il motore della mangiatoia

## Installazione

Serve Python 3.10 o superiore.

```bash
git clone https://github.com/sebastiano242196/vacche.git
cd vacche
python3 -m venv venv
source venv/bin/activate          # Windows: .\venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install pillow                # per le foto nelle schede
```

Sul Raspberry Pi servono anche:

```bash
pip install RPi.GPIO spidev
```

Su Windows e macOS togli `mfrc522` da `requirements.txt` se l'installazione fallisce: l'applicazione parte lo stesso in modalità simulazione.

La cartella `venv/` presente nel repository è stata creata su Windows e non funziona su altri sistemi: crea sempre un ambiente nuovo come sopra.

## Avvio

Applicazione completa (PC o Raspberry Pi):

```bash
python nuova_gui.py
```

- Seleziona una scheda e premi **Mostra Dieta** per vedere la razione.
- **Nuova Vacca** e **Modifica** aggiornano l'anagrafica; **Salva Dati** scrive `vacche.csv`.
- **Gestione Pasti** apre lo storico, dove si possono correggere o eliminare i record.
- **Avvia Sistema Autom.** avvia la mangiatoia: il riquadro di log mostra tag letti, calcoli e comandi inviati.

Solo mangiatoia, senza interfaccia, sul Raspberry Pi:

```bash
python comandoGiri.py
```

`comandoGiri.py` usa percorsi assoluti (`/home/admin/vacche/...`): modificali in cima al file se il progetto è in un'altra cartella.

## Aggiungere una vacca

1. Leggi l'UID del tag (compare nel log quando lo avvicini al lettore).
2. In `nuova_gui.py` premi **Nuova Vacca** e usa l'UID come `id`, oppure aggiungi una riga a `vacche.csv`:

```csv
id,name,image,model,Peso_Corporeo_kg,BCS,DIM_Giorni_Lattazione,Parita,Giorni_Gravidanza,Produzione_Latte_kg,Grasso_perc,Proteine_perc,SCC,Ruminazione_min,pH_Ruminale,BHB_mmol_L,Manure_Score
213926159911,Bianca,immagini/1.png,models/cow.glb,650.0,3.25,100.0,2.0,30.0,35.0,3.8,3.3,50000.0,500.0,6.2,0.6,3.0
```

## Problemi noti

- `comandoGiri.py`, `test.py` e `trova.py` leggono solo i primi 2 valori del modello, come se fossero foraggi e concentrati totali. Il modello attuale restituisce 10 ingredienti, quindi quei numeri non sono i totali: per i calcoli corretti usa `nuova_gui.py` o `dieta.calcola_razioni`. `test.py` passa anche il campo `THI`, che il modello attuale non usa.
- `nuova_gui.py` legge il tag con `reader.read()`, mentre `comandoGiri.py` usa `reader.read_id()` per evitare l'errore `AUTH ERROR` del lettore. Se compare quell'errore, usa `read_id()` anche nella GUI.
- Viene erogato solo il foraggio: i concentrati sono calcolati e registrati, ma non c'è ancora un secondo motore.
- `requirements.txt` indica scikit-learn 1.7.2, mentre il modello è stato salvato con la 1.6.1. Funziona, ma scikit-learn mostra un avviso: per eliminarlo installa `scikit-learn==1.6.1`.
- `start.sh` lancia `gui_vacche.py` e poi `comandoGiri.py` uno dopo l'altro: il secondo parte solo quando chiudi la finestra. Per l'uso normale avvia `nuova_gui.py`.

## Autori

Progetto di team per STEAM 2026: [sebastiano242196](https://github.com/sebastiano242196) e [Leoook](https://github.com/Leoook).
