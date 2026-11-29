## Pinagem do ESP32

| Componente / Função | Pino do ESP32 | Observação                                |
|---------------------|:-------------:|-------------------------------------------|
| RTC DS3231 – SDA    |    GPIO 21    | Comunicação I2C                           |
| RTC DS3231 – SCL    |    GPIO 22    | Comunicação I2C                           |
| PCA9685 – SDA       |    GPIO 21    | Compartilha o barramento I2C              |
| PCA9685 – SCL       |    GPIO 22    | Compartilha o barramento I2C              |
| Reed Switch 1       |    GPIO 4     | Entrada digital                           |
| Reed Switch 2       |    GPIO 34    | Entrada digital com pull-up externo 10 kΩ |
| Reed Switch 3       |    GPIO 25    | Entrada digital                           |
| Reed Switch 4       |    GPIO 26    | Entrada digital                           |
| Reed Switch 5       |    GPIO 27    | Entrada digital                           |
| Reed Switch 6       |    GPIO 32    | Entrada digital                           |
| Reed Switch 7       |    GPIO 35    | Entrada digital com pull-up externo 10 kΩ |
| LED 1               |    GPIO 13    | Saída digital                             |
| LED 2               |    GPIO 14    | Saída digital                             |
| LED 3               |    GPIO 16    | Saída digital                             |
| LED 4               |    GPIO 17    | Saída digital                             |
| LED 5               |    GPIO 18    | Saída digital                             |
| LED 6               |    GPIO 19    | Saída digital                             |
| LED 7               |    GPIO 23    | Saída digital                             |
| Buzzer              |    GPIO 33    | Acionamento por transistor NPN            |

## Controle dos servomotores

Os sete servomotores SG90 são controlados pelo driver PCA9685, que recebe os comandos do ESP32 por meio da comunicação I2C.

| Compartimento | Canal PCA9685 | Atuador    |
|:-------------:|:-------------:|------------|
|       1       |    Canal 0    | Servo SG90 |
|       2       |    Canal 1    | Servo SG90 |
|       3       |    Canal 2    | Servo SG90 |
|       4       |    Canal 3    | Servo SG90 |
|       5       |    Canal 4    | Servo SG90 |
|       6       |    Canal 5    | Servo SG90 |
|       7       |    Canal 6    | Servo SG90 |