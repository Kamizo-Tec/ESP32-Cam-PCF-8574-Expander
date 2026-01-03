# ESP32-Cam-PCF-8574-Expander
ESP32-Cam with PCF 8574 Expander

```
#include "esp_camera.h"
#include <WiFi.h>
#define CAMERA_MODEL_AI_THINKER // Has PSRAM

#include "Arduino.h"
#include <Wire.h> // l2c
#include "expander.h" 

#define INTERRUPT_PIN 12 
#define RELAY_DOOR_OPEN P1  //  - Door open (PCF8574 Pin P0)
#define RELAY_DOOR_CLOSE P2  //  - Door close (PCF8574 Pin P1)
#define RELAY_LIGHT P3 //   - Light on  (PCF8574 Pin P3)
#define RELAY_FAN P4  //   fan / heater (PCF8574 Pin P2)

#define DOOR_SWITCH_OPEN P7
#define DOOR_SWITCH_CLOSE P6 

// SDA 13 / SDL 14  // only possible configuration working
#define SDA_PIN 13     
#define SCL_PIN 14  
PCF8574 expander(0x20, SDA_PIN, SCL_PIN);

```
