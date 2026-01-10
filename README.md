Configuración del platformio.ini de ejercicios con framework Arduino
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed= 115200

Configuración del platformio.ini del ejercicio 1 con framework espidf
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = espidf
monitor_speed= 115200
Configuración del wokwi.toml
[wokwi]
version = 1
firmware = '.pio\build\esp32dev\firmware.bin' (cambiar por la ubicacion local si difiere)
elf = '.pio\build\esp32dev\firmware.elf' (cambiar por la ubicacion local si difiere)
rfc2217ServerPort = 4000

Codigo del diagram.json
{
  "version": 1,
  "author": "Kevin Andy Morán Choez",
  "editor": "wokwi",
  "parts": [
    { "type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {} },
    { "type": "wokwi-led", "id": "led1", "top": -13.2, "left": 147.8, "attrs": { "color": "red" } }
  ],
  "connections": [
    ["led1:A", "esp:2", "green", [ "v0" ]],
    ["led1:C", "esp:GND.2", "green", [ "v0" ]],

    ["esp:17", "$serialMonitor:RX", "", []],
    ["esp:16", "$serialMonitor:TX", "", []],
    ["esp:GND.1", "$serialMonitor:GND", "", []]
  ],
  "dependencies": {}
}
