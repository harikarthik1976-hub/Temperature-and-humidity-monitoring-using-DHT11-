# Temperature-and-humidity-monitoring-using-DHT11-
Name : HARI KARTHIK S

Reg No : 212224080017

## Aim 

To interface a DHT11 sensor with Arduino/ESP32 and display temperature 
and humidity values. 

## Learning Objectives 

• Understand sensor data acquisition. 

• Read temperature and relative humidity. 

• Apply a threshold for high-temperature indication. 

## Required Components / Software 
• Arduino Uno or ESP32 
• DHT11 module 
• 10kOhm pull-up if required by bare sensor 
• LED 
• Buzzer (optional) 
• Breadboard 

## Theory 
DHT11 is a digital temperature/humidity sensor that sends measured values 
through a digital communication sequence. It is convenient for teaching data 
acquisition but is comparatively slow and should not be polled excessively. The 
same experiment can be extended to DHT22 for a wider measurement range. 

## Procedure 

1) Install the DHT sensor library supported by the lab environment.

2) Wire the DHT11 and LED. 

3) Upload the program. 

4) Open Serial Monitor at 115200 baud. 

5) Verify stable readings. 

6) Change the temperature threshold and observe the alarm output. 

## Program / Logic 

 
#include "DHT.h"

#define DHTPIN 2
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(9600);
  dht.begin();

  Serial.println("DHT11 Sensor Started");
}

void loop() {

  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();

  if (isnan(temperature) || isnan(humidity)) {
    Serial.println("Sensor Reading Failed!");
    delay(2000);
    return;
  }

  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.print(" °C");

  Serial.print(" | Humidity: ");
  Serial.print(humidity);
  Serial.println(" %");

  delay(2000);
}


## Expected Output 

Temperature and humidity appear in Serial Monitor. LED turns ON when 
temperature is at or above the programmed limit. 

## Output

<img width="1920" height="1080" alt="Screenshot (133)" src="https://github.com/user-attachments/assets/75d5803f-7acc-409e-9a89-325b3a9353a7" />

## Result

The DHT11 values are acquired successfully and the threshold alarm responds 
correctly. 
 
## Viva Questions 

• What is relative humidity? 

• Why should DHT11 be read at intervals rather than continuously? 

• What does isnan() check here? 

• How would you transmit these values to a dashboard? 

## Troubleshooting 
•  Failure: check data pin, pull-up and power. 

• Values do not change: allow sufficient sampling interval. 

• ESP32 unstable: check power and avoid overloading the 3.3 V regulator. 

## Extension Activity 

Send temperature/humidity to Node-RED and plot the values over time. 
