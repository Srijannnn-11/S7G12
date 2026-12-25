# FactoryPulse: Industrial Energy & Process Utility Analytics

## 1. Project Title and Description

**FactoryPulse: Industrial Energy & Process Utility Analytics**

FactoryPulse is an IoT-based smart monitoring and automation project
using the ESP32 DevKit V1. It monitors temperature, humidity, soil
moisture, water level, and water flow using connected sensors. The
system also uses a relay module to control a 5V mini water pump,
demonstrating how sensor-based monitoring can support better water and
utility management.

## 2. Group Members

    S. No. Name             Roll Number
  -------- ---------------- -------------
         1 A. Srijan        2620030689
         2 S. Harshith      2620030389
         3 A. Pavan Durga   2620090098
         4 K. Jashwanth     2620080096

## 3. Hardware Components Used

    No. Component                           Quantity
  ----- --------------------------------- ----------
      1 ESP32 DevKit V1                            1
      2 Capacitive Soil Moisture Sensor            2
      3 DHT11 Sensor                               1
      4 5V Mini Water Pump                         1
      5 5V Single Channel Relay Module             1
      6 HC-SR04 Ultrasonic Sensor                  1
      7 YF-S201 Water Flow Sensor                  1
      8 830-Point Breadboard                       1
      9 Jumper Wire Kit                            1
     10 5V Power Supply                            1
     11 Silicone Water Pipe                      2 m
     12 USB Data Cable                             1
     13 Resistor Kit                               1
     14 Screw Terminal Connectors              1 set
     15 Waterproof Enclosure                       1
     16 Water Container                            1
     17 Small Plant Pots                           2
     18 Soil                                1 packet
     19 Pipe Connectors                        1 set

## 4. Block Diagram

``` mermaid
flowchart TD
    A["DHT11<br/>Temperature & Humidity"]
    B["Capacitive Soil Moisture Sensors"]
    C["HC-SR04<br/>Water Level"]
    D["YF-S201<br/>Water Flow"]
    E["ESP32 DevKit V1<br/>Main Controller"]
    F["Relay Module"]
    G["5V Mini Water Pump"]
    H["Monitoring of Sensor Readings"]

    A --> E
    B --> E
    C --> E
    D --> E
    E --> F
    F --> G
    E --> H
```

## 5. Circuit Diagram

### Pin Connections

  Component                     ESP32 Pin
  ----------------------------- -----------
  DHT11 Data                    GPIO 4
  Soil Moisture Sensor Output   GPIO 34
  HC-SR04 TRIG                  GPIO 5
  HC-SR04 ECHO                  GPIO 18
  YF-S201 Signal                GPIO 27
  Relay Module Input            GPIO 26

``` mermaid
flowchart LR
    DHT["DHT11"] -->|"GPIO 4"| ESP["ESP32 DevKit V1"]
    SOIL["Soil Moisture Sensor"] -->|"GPIO 34"| ESP
    ESP -->|"GPIO 5: TRIG"| US["HC-SR04"]
    US -->|"ECHO: GPIO 18"| ESP
    FLOW["YF-S201"] -->|"GPIO 27"| ESP
    ESP -->|"GPIO 26"| RELAY["Relay Module"]
    RELAY --> PUMP["5V Mini Water Pump"]
```

**Note:** The HC-SR04 ECHO signal is commonly 5V. Use a suitable voltage
divider or level shifter before connecting it to the ESP32's 3.3V GPIO.
Do not power the pump directly from an ESP32 GPIO pin. The supplied code
currently reads one soil-moisture sensor, although the hardware list
contains two.

## 6. Complete Source Code

The following is the supplied ESP32 dry-run code with comments added for
clarity. It reads sensor values and toggles the relay every three
seconds for testing.

``` cpp
#include "DHT.h"

// Pin definitions
#define DHTPIN 4
#define SOIL_PIN 34
#define TRIG_PIN 5
#define ECHO_PIN 18
#define FLOW_PIN 27
#define RELAY_PIN 26

// Initialize the DHT11 sensor
DHT dht(DHTPIN, DHT11);

// Variables for flow pulse counting and relay control
volatile int pulses = 0;
bool relayOn = false;
unsigned long lastToggle = 0;

// Interrupt function to count flow sensor pulses
void IRAM_ATTR countPulse() {
  pulses++;
}

// Control the active-low relay
void setRelay(bool on) {
  relayOn = on;
  digitalWrite(RELAY_PIN, on ? LOW : HIGH);
}

// Measure distance using the HC-SR04 ultrasonic sensor
float readDistanceCm() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);

  digitalWrite(TRIG_PIN, LOW);

  // Measure the echo pulse duration
  long d = pulseIn(ECHO_PIN, HIGH, 30000);

  if (d == 0) {
    return -1;  // No echo received
  }

  // Convert echo duration into distance in centimetres
  return d * 0.0343 / 2;
}

void setup() {
  // Start serial communication
  Serial.begin(115200);

  // Initialize the DHT11 sensor
  dht.begin();

  // Configure sensor pins
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(FLOW_PIN, INPUT);

  // Configure relay pin and keep relay OFF initially
  pinMode(RELAY_PIN, OUTPUT);
  setRelay(false);

  // Attach interrupt to count flow sensor pulses
  attachInterrupt(digitalPinToInterrupt(FLOW_PIN), countPulse, FALLING);

  Serial.println("Dry run started");
}

void loop() {
  // Toggle the relay every three seconds for testing
  if (millis() - lastToggle >= 3000) {
    setRelay(!relayOn);
    lastToggle = millis();
  }

  // Safely read and reset the pulse counter
  noInterrupts();
  int p = pulses;
  pulses = 0;
  interrupts();

  // Read temperature and humidity
  float t = dht.readTemperature();
  float h = dht.readHumidity();

  // Display temperature
  Serial.print("Temp: ");
  if (isnan(t)) {
    Serial.print("ERROR");
  } else {
    Serial.print(t);
  }

  // Display humidity
  Serial.print(" C | Hum: ");
  if (isnan(h)) {
    Serial.print("ERROR");
  } else {
    Serial.print(h);
  }

  // Display soil moisture sensor reading
  Serial.print(" % | Soil: ");
  Serial.print(analogRead(SOIL_PIN));

  // Display ultrasonic distance
  Serial.print(" | Dist: ");
  Serial.print(readDistanceCm());
  Serial.print(" cm | Flow pulses: ");

  // Display flow sensor pulse count
  Serial.print(p);

  // Display relay status
  Serial.print(" | Relay: ");
  Serial.println(relayOn ? "ON" : "OFF");

  // Wait one second before the next reading
  delay(1000);
}
```

## 7. Project Report

### Introduction

FactoryPulse is an IoT-based monitoring and automation prototype
designed to monitor environmental conditions and water-related
parameters. The ESP32 DevKit V1 acts as the main controller and receives
data from the connected sensors.

### Problem Statement

Industries may face difficulties monitoring water usage and
environmental conditions. Manual monitoring can make it difficult to
identify excessive water consumption, leakage, and inefficient resource
usage in time.

### Aim

To develop an ESP32-based system that monitors water flow, water level,
temperature, humidity, and soil moisture, and demonstrates water-pump
control using a relay module.

### Working Principle

The DHT11 measures temperature and humidity, capacitive sensors measure
soil moisture, the HC-SR04 measures distance to the water surface, and
the YF-S201 generates pulses corresponding to water flow. The ESP32
reads these signals and controls the relay connected to the mini water
pump. Sensor readings and relay status are displayed through the Serial
Monitor.

### Conclusion

FactoryPulse demonstrates the use of IoT sensors and an ESP32 controller
for monitoring environmental and water-related parameters. It also
demonstrates relay-based pump switching. The prototype provides a
foundation for developing a more complete smart utility-monitoring and
automation system.

**Implementation note:** In the supplied code, the relay toggles every
three seconds for dry-run testing. It is not yet controlled by sensor
thresholds. The code also reads one soil-moisture sensor, while the
component list includes two.
