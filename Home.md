Esta es la guía paso a paso para poner a funcionar el sistema LectorRFID y Receptor de tags Wifi.

# Importante!!!
* La antena del Arduino UNO Wifi es muy delicada y se rompe de tocarla con la mano, por eso viene con esa caja transparente.
* El conector de antena del RFID es muy delicado, por lo que una vez conectado, fijar el cable muy muy bien a la placa, con pegamento o gomas, para no tirar del conector al manipularlo.

# Router
Crear una red en la banda 2.4 Ghz de nombre RFID y password rfidrfid

# Smartphone
Instalar APK.
Conectarse a la red RFID.
Configurar Android para que no gire la pantalla.
Link APK:
https://github.com/aeracoop/RFID-Detector/raw/master/ReceptorRFID/build/receptorrfid_release_signed.apk


# Lector RFID+Arduino

## Hardware:
* Colocar el adhesivo térmico. Aislar bien el conector USB de Arduino que puede hacer contacto con la placa.
* Soldar pines por abajo de la placa RFID.
* Colocar el Switch en SW_UART.
* La alimentación se debe realizar con un BEC de 5V. Medir el voltaje antes para asegurar no quemar la placa. Colocar 5V al pin +5V, y el negativo al pin GND. De esta manera con el BEC alimentamos el lector y el arduino a la vez.

## Software

1. Instalar Arduino.
2. Instalar librerias desde la interfaz de arduino (buscando por nombre):
* WifiNina
* Sparkfun Simultaneous RFID
Puede ser que al conectar el arduino pida instalar alguna lubreria extra del Arduino UNO Wifi, instalarlas todas.
3. Descargar el código descargando este fichero:
* https://github.com/aeracoop/RFID-Detector/archive/master.zip
4. En la carpeta RFID-Detector/WiFiRfidSender/ está el código para abrir y subir con Arduino.

## Antena

Una vez comprobado que el lector lee (acercas un tag y pita) se procede a instalar la antena externa siguiendo las instrucciones en:
* https://learn.sparkfun.com/tutorials/simultaneous-rfid-tag-reader-hookup-guide/using-an-external-antenna

Antes de conectar el cable de antena, seguir las recomendaciones para no romper el conector:
* https://learn.sparkfun.com/tutorials/three-quick-tips-about-using-ufl

Básicamente en ANT Select, quitar la gota de estaño de hacia la antena onboard y colocar una gota de estaño hacia el conector.
Una vez conectada la antena, se puede ir al código y cambiar la variable readPower a 2700 para potencia máxima. A partir de este momento el lector puede calentarse, no tenerlo encendido por varias horas por que puede calentarse demasiado.

# Salida

En un funcionamiento normal, se puede esperar esta salida:
Welcome to WifiRFIDSender.
Attempting to connect to SSID: 
Casa Crespo 2.4GHz
Connected to wifi
SSID: Casa Crespo 2.4GHz
IP Address: 192.168.0.197
signal strength (RSSI):-67 dBm

Waiting for a connection...
Client connected.
 rssi[-47] freq[925800] time[922] epc[E2 0 0 19 74 0 0 23 25 10 16 DD ]
tagID: e20019740023251016dd
 rssi[-45] freq[924800] time[472] epc[E2 0 0 19 74 0 0 23 25 10 16 DD ]
tagID: e20019740023251016dd
Bad CRC
