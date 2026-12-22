# stm32_sensor_logger

NUCLEO-F446RE ile DHT11, ADXL345 ve 10K potansiyometre kullanılarak yapılmış bir sensör kayıt projesi. DHT11, hazır kütüphane kullanılmadan okundu. HAL_Delay yeterli gelmediği için TIM6 (1 MHz) tabanlı `delay_us` fonksiyonu yazıldı. ADXL345'ten alınan veri önce I2C ile, ardından SPI ile okundu. Tüm veriler UART üzerinden CSV formatında dışarı aktarıldı.

## Donanım

- NUCLEO-F446RE
- DHT11
- ADXL345
- 10K Potansiyometre
- UNI-T UT33A Multimetre
- ST-LINK sanal COM Portu
- Jumper, BreadBoard

## Bağlantılar

![Bağlantı şeması](docs/sensor-logger.png)

| Parça | Parça pini | NUCLEO pini |
|-------|------------|-------------|
| Potansiyometre | Orta uç | PA0 (A0) |
| DHT11 | S (veri) | PA10 (D2) |
| ADXL345 | CS | PB6 (D10) |
| ADXL345 | SCL (SPI saat) | PA5 (D13) |
| ADXL345 | SDA (MOSI) | PA7 (D11) |
| ADXL345 | SDO (MISO) | PA6 (D12) |

Tüm parçalar NUCLEO'nun 3V3 çıkışından beslenir.