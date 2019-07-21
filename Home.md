Esta es la guía paso a paso para poner a funcionar el sistema LectorRFID y Receptor de tags Wifi.

# Router
Crear una red en la banda 2.4 Ghz de nombre RFID y password rfidrfid

# Smartphone
Instalar APK.
Conectarse a la red RFID.


# Lector RFID+Arduino

## Hardware:
- Colocar el adhesivo térmico. Aislar bien el conector USB de Arduino que puede hacer contacto con la placa.
- Soldar pines por abajo de la placa RFID.
- Colocar el Switch en SW_UART.

## Software

1. Instalar Arduino.
2. Instalar librerias desde la interfaz de arduino (buscando por nombre):
* WifiNina
* Sparkfun Simultaneous RFID
Puede ser que al conectar el arduino pida instalar alguna lubreria extra del Arduino UNO Wifi, instalarlas todas.
3. Copy paste del código y subirlo al Arduino.



