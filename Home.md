Esta es la guía paso a paso para poner a funcionar el sistema LectorRFID y Receptor de tags Wifi.

# Importante!!!
* La antena del Arduino UNO Wifi es muy delicada y se rompe de tocarla con la mano, por eso viene con esa caja transparente.
* El conector de antena del RFID es muy delicado, por lo que una vez conectado, fijar el cable muy muy bien a la placa, con pegamento o gomas, para no tirar del conector al manipularlo.

# Router
Crear una red en la banda 2.4 Ghz de nombre RFID y password rfidrfid

# Smartphone
Instalar APK.
Conectarse a la red RFID.


# Lector RFID+Arduino

## Hardware:
* Colocar el adhesivo térmico. Aislar bien el conector USB de Arduino que puede hacer contacto con la placa.
* Soldar pines por abajo de la placa RFID.
* Colocar el Switch en SW_UART.
* La alimentación se debe realizar colocando 5V al pin +5V, y el negativo a GND. De esta manera con el BEC alimentamos el lector y el arduino a la vez.

## Software

1. Instalar Arduino.
2. Instalar librerias desde la interfaz de arduino (buscando por nombre):
* WifiNina
* Sparkfun Simultaneous RFID
Puede ser que al conectar el arduino pida instalar alguna lubreria extra del Arduino UNO Wifi, instalarlas todas.
3. Copy paste del código y subirlo al Arduino.

## Antena

Una vez comprobado que el lector lee (acercas un tag y pita) se procede a instalar la antena externa siguiendo las instrucciones en:
* https://learn.sparkfun.com/tutorials/simultaneous-rfid-tag-reader-hookup-guide/using-an-external-antenna

Antes de conectar el cable de antena, seguir las recomendaciones para no romper el conector:
* https://learn.sparkfun.com/tutorials/three-quick-tips-about-using-ufl

Básicamente en ANT Select, quitar la gota de estaño de hacia la antena onboard y colocar una gota de estaño hacia el conector.
Una vez conectada la antena, se puede ir al código y cambiar la variable readPower a 2700 para potencia máxima. A partir de este momento el lector puede calentarse, no tenerlo encendido por varias horas por que puede calentarse demasiado.

