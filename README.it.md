[English](README.md) | Italiano

# SmartSafe

Cassaforte Bluetooth su STM32: si apre con un codice inviato dal telefono e si attiva solo quando qualcuno si avvicina.

![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)
![STM32](https://img.shields.io/badge/STM32-03234B?logo=stmicroelectronics&logoColor=white)
![Bluetooth LE](https://img.shields.io/badge/Bluetooth%20LE-0082FC?logo=bluetooth&logoColor=white)
![Event Driven](https://img.shields.io/badge/Event%20Driven-555555)
![Low Power](https://img.shields.io/badge/Low%20Power-555555)

**Autori:** Eglantin Jani ([@eglantinjani](https://github.com/eglantinjani))

**Periodo:** Luglio 2026

## Contesto

Progetto sviluppato per il corso **Digital Programmable Systems**.

## Demo

![Tutti i componenti collegati sull'anta](docs/images/collegato.jpg)

<p>
  <img src="docs/images/prototipo.jpg" width="45%" alt="Prototipo">
  <img src="docs/images/dentro.jpg" width="45%" alt="Interno della cassaforte">
</p>

## Funzionalità

- Apertura con un codice inviato via Bluetooth Low Energy
- Accende display e Bluetooth quando qualcuno è entro 70 cm
- Resta in basso consumo STOP quando non c'è nessuno
- Mostra sul display lo stato della cassaforte e la distanza
- Firmware a eventi basato sul Sequencer di ST e sui virtual timer

## Hardware

- Scheda ST NUCLEO-WB09KE
- Sensore a ultrasuoni HC-SR04 con partitore 1 kΩ / 2 kΩ su ECHO
- Servomotore SG90
- Display LCD 16x2 con adattatore I2C PCF8574
- Breadboard, resistenze e cavetti

<p>
  <img src="docs/images/scheda.jpg" width="32%" alt="Scheda NUCLEO-WB09KE">
  <img src="docs/images/servo.jpg" width="24%" alt="Servo SG90">
  <img src="docs/images/breadboard.jpg" width="40%" alt="Cablaggio su breadboard">
</p>

![Partitore di tensione](docs/images/partitore.png)

## Pinout

| Pin | Funzione | Componente |
|---|---|---|
| PA9 | TIM17_CH1 PWM | Servo |
| PA8 | GPIO output | HC-SR04 TRIG |
| PA11 | GPIO input | HC-SR04 ECHO tramite partitore |
| PB6 | I2C1_SCL | Display |
| PB7 | I2C1_SDA | Display |
| PA0 | GPIO input | Pulsante B1 |
| PB5 | GPIO input | Pulsante B2 |

![Pinout](docs/images/pinout.png)

## Installazione

Il repository contiene solo i file modificati rispetto all'esempio di ST. Requisiti: STM32CubeIDE e il pacchetto STM32CubeWB0 V1.5.0.

1. Copia l'esempio `Projects/NUCLEO-WB09KE/Applications/BLE/BLE_p2pServer` dal pacchetto STM32CubeWB0.
2. In CubeMX attiva I2C1 su PB6/PB7, TIM2 con prescaler 63, TIM17 PWM su PA9 con prescaler 63, PA8 come output e PA11 come input.
3. Nel servizio BLE imposta la caratteristica `PIN_C` a 20 byte con lunghezza variabile e genera il codice.
4. Copia le cartelle `Core` e `STM32_BLE` di questo repository sopra il progetto, sostituendo i file.
5. Compila e carica sulla scheda da STM32CubeIDE.

## Uso

1. Avvicinati alla cassaforte: il display si accende e la cassaforte compare tra i dispositivi Bluetooth.
2. Connettiti con ST BLE Toolbox o un'altra app BLE.
3. Scrivi `APRI` sulla caratteristica `PIN_C` per aprire.
4. Scrivi qualsiasi altro valore per chiudere.

## Documentazione

- [report.pdf](report.pdf): report del progetto, in inglese

## Versioni

| Branch | Contenuto |
|---|---|
| [`main`](../../tree/main) | Versione finale |
| [`exam`](../../tree/exam) | Versione presentata all'esame |

## Struttura

```
smartsafe/
├── Core/
│   ├── Inc/                      # configurazione app, header libreria LCD
│   └── Src/
│       ├── main.c                # periferiche, funzioni servo e distanza
│       ├── app_entry.c           # task del Sequencer e virtual timer
│       └── i2c-lcd.c             # libreria LCD
├── STM32_BLE/App/
│   ├── p2p_server.c              # servizio GATT
│   └── p2p_server_app.c          # logica di apertura e chiusura
├── docs/images/                  # foto e schemi
└── report.pdf                    # report del progetto
```

## Licenza

MIT
