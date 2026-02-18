# GreenPulse BioPod

Progetto "stra figo" per la scuola: una **serra intelligente in miniatura** con sensori ambientali e del suolo, attuatori automatici (pompa acqua, luce di crescita, ventola), backend locale, dashboard web e logica predittiva base.

L'idea unisce il concetto EcoClass con un caso più avanzato: invece di monitorare solo l'aula, monitori e controlli in automatico il "corpo" della pianta.

---

## 1) Obiettivo del progetto

Realizzare un sistema IoT che:

- misura in tempo reale:
  - temperatura e umidità dell'aria,
  - umidità del terreno,
  - qualità dell'aria (indice gas/CO2 equivalente),
  - luminosità,
  - livello acqua nel serbatoio,
- decide automaticamente quando:
  - irrigare con una pompetta,
  - accendere una lampada LED grow,
  - attivare ventola/allarme,
- salva i dati su database,
- mostra tutto in una dashboard web con storico e stato salute pianta,
- genera notifiche di rischio (troppa poca acqua, caldo eccessivo, serbatoio vuoto, ecc.).

---

## 2) Distinta base hardware (versione "complessa ma fattibile")

### Controller

- ESP32 DevKit v1 (Wi-Fi integrato)

### Sensori principali

- DHT22 (meglio del DHT11 per precisione)
- Sensore umidità suolo capacitivo (consigliato, meno corrosione)
- MQ-135 (qualità aria/gas)
- BH1750 (luminosità in lux, via I2C)
- Sensore livello acqua (galleggiante o analogico)

### Attuatori

- Mini pompa acqua 5V/6V + tubicino
- Modulo relè 1 canale (o MOSFET) per pilotare la pompa
- LED grow (o strip LED 12V) + alimentazione dedicata
- Ventolina 5V (opzionale ma scenica)
- Buzzer + LED RGB di stato

### Sicurezza elettrica

- Alimentatore separato per carichi (pompa/luci)
- Massa comune tra ESP32 e alimentazione attuatori
- Diodo flyback sulla pompa se pilotata con transistor/MOSFET

---

## 3) Wiring consigliato (ESP32)

> Nota: i pin si possono cambiare. Evita pin "strapping" critici in avvio.

- DHT22 DATA -> GPIO 4
- Umidità suolo analogica -> GPIO 34
- MQ-135 analogico -> GPIO 35
- BH1750 SDA -> GPIO 21, SCL -> GPIO 22
- Livello acqua -> GPIO 27 (digitale) o GPIO 32 (analogico)
- Relè pompa -> GPIO 18
- Relè/driver luce -> GPIO 19
- Ventola -> GPIO 23
- Buzzer -> GPIO 5
- LED RGB (R,G,B) -> GPIO 13, 12, 14

Alimentazione:

- ESP32 via USB
- Sensori a 3.3V/5V secondo specifiche modulo
- Pompa e luce con alimentazione esterna (non dal pin ESP32)

---

## 4) Logica intelligente (core del progetto)

### 4.1 Stato salute della pianta (Plant Health Score)

Calcola uno score 0-100 con pesi:

- suolo (40%),
- temperatura (20%),
- umidità aria (15%),
- luce (15%),
- qualità aria (10%).

Esempio:

- score >= 80 -> Stato OTTIMO
- 60-79 -> Stato BUONO
- 40-59 -> ATTENZIONE
- < 40 -> CRITICO

### 4.2 Irrigazione automatica

Regole base:

- Se umidità suolo < soglia_min e serbatoio ok -> attiva pompa per X secondi.
- Dopo irrigazione attendi 2-3 min e ricontrolla (isteresi, evita loop continui).
- Limite max irrigazioni/ora per sicurezza.

### 4.3 Luce intelligente

- Se lux sotto soglia e fascia oraria "giorno" -> accendi luce grow.
- Se supera ore massime luce giornaliera -> spegni per rispettare fotoperiodo.

### 4.4 Gestione anomalie

- Serbatoio vuoto -> blocca pompa + allarme buzzer/rosso.
- Temperatura troppo alta -> ventola ON + allarme.
- Sensore non risponde -> stato DEGRADED con fallback.

---

## 5) Backend (XAMPP + MySQL + PHP)

## 5.1 Database

```sql
CREATE DATABASE IF NOT EXISTS greenpulse;
USE greenpulse;

CREATE TABLE misurazioni (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  temperatura FLOAT,
  umidita_aria FLOAT,
  umidita_suolo INT,
  aria_quality INT,
  lux INT,
  livello_acqua INT,
  pompa_on TINYINT(1),
  luce_on TINYINT(1),
  ventola_on TINYINT(1),
  health_score INT,
  stato VARCHAR(20),
  data_ora TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE eventi (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  tipo VARCHAR(30),
  severita VARCHAR(10),
  messaggio VARCHAR(255),
  data_ora TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 5.2 API PHP (esempio endpoint)

Cartella: `C:\xampp\htdocs\greenpulse\api\`

- `inserisci.php` -> riceve dati da ESP32 (POST)
- `evento.php` -> salva alert/eventi
- `ultimo.php` -> restituisce ultimo snapshot JSON
- `storico.php` -> ultimi N campioni per grafici

Miglioria importante: usa query preparate (`prepare`/`bind_param`) e una API key semplice per evitare invii esterni non autorizzati.

---

## 6) Firmware ESP32 (architettura)

Usa task periodici con `millis()` (no `delay` lunghi):

- Task sensori ogni 5s
- Task controllo attuatori ogni 5s
- Task invio dati ogni 30s
- Task heartbeat/log seriale ogni 10s

Pipeline consigliata:

1. Leggi sensori
2. Normalizza valori (range attesi)
3. Calcola score
4. Applica regole attuatori
5. Invia a server + logga eventi

Extra "wow":

- modalità `AUTO` / `MANUALE` da dashboard,
- endpoint per comandare pompa/luce da browser,
- calibrazione guidata sensore suolo (valore aria/acqua e mapping %).

---

## 7) Frontend dashboard (idea moderna)

Pagina `index.php` + Chart.js:

- Card metriche realtime (temperatura, umidità, suolo, lux, aria)
- Stato pianta con badge colore (ottimo/buono/attenzione/critico)
- Grafico ultime 24h
- Timeline eventi/allarmi
- Pulsanti manuali (pompa ON 5s, luce ON/OFF, ventola ON/OFF)

UX utile per prof:

- semaforo grande stile "control room",
- indicatore "autonomia acqua" stimata,
- sezione "raccomandazioni" (es. "Aumenta luce diurna di 1h").

---

## 8) Piano dimostrazione (5-7 minuti)

1. Introduzione problema: piante dimenticate / irrigazione sbagliata.
2. Mostra hardware reale (sensori + attuatori).
3. Simula terra secca -> pompa parte da sola.
4. Copri sensore luce -> LED grow si accende.
5. Scollega sensore/livello acqua -> allarme in dashboard.
6. Mostra storico dati e motiva decisioni automatiche.

Messaggio finale: non è solo monitoraggio, è **controllo intelligente con feedback**.

---

## 9) Rischi e mitigazioni (sezione progetto)

- **Wi-Fi assente** -> buffer locale in RAM e retry con backoff.
- **Sensore guasto** -> flag errore + esclusione dal calcolo score.
- **Pompa bloccata ON** -> timeout massimo hardware/software.
- **Valori rumorosi** -> media mobile su 3-5 campioni.
- **Serbatoio vuoto** -> blocco preventivo irrigazione.
- **Falsi allarmi MQ-135** -> fase di warm-up e calibrazione iniziale.

---

## 10) Roadmap extra (livello top)

- Notifiche Telegram quando stato = CRITICO.
- Modello predittivo semplice (stima quando irrigare prossima volta).
- PWA installabile su smartphone.
- Multi-vaso (più nodi ESP32 su stesso backend).

---

## 11) Consegna scolastica pronta

Se vuoi, puoi usare questa struttura per la relazione:

1. Analisi del problema
2. Requisiti funzionali e non funzionali
3. Architettura hardware/software
4. Implementazione
5. Test e validazione
6. Rischi e contromisure
7. Sviluppi futuri

In questo modo il progetto risulta **complesso, completo e dimostrabile** con costo contenuto.
