# Firmware

Aquí va el programa del XIAO ESP32-S3 (Arduino IDE o PlatformIO).

Lo que hace el firmware:

1. Inicia el bus I²C (SDA / SCL) con los sensores MPU-6050 y VL53L0X.
2. Lee aceleración y giro del MPU-6050 y la distancia del VL53L0X.
3. Organiza los datos y los envía por el monitor serial.

> Pendiente: subir el código `.ino` usado en las pruebas.
