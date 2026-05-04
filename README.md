# EJEMPLO-TARJETA-ENTRENADORA-ESP32
El propósito principal de esta tarjeta entrenadora basada en el microcontrolador ESP32 es proporcionar una plataforma de desarrollo integral, versátil y lista para su uso en aplicaciones de electrónica e Internet de las Cosas (IoT).  A continuación se presenta un ejemplo de código usando la plataforma UBIDOTS.
EQUIPO: CARLOS DANIEL BAUTISTA SALGADO / DIEGO MUÑOZ ROMERO / VICTOR ALVAREZ
#include "UbidotsESPMQTT.h"
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <max6675.h>
#include <Stepper.h>

/****************************************
 * Definiciones de Ubidots
 ****************************************/
#define TOKEN "BBUS-tj4fhSrvCTtUzbO67raQF8cYxRz4Ne" 
#define WIFINAME "munozclan_2.4Gnormal"
#define WIFIPASS "24680dsc"
#define DEVICE_LABEL "esp32" 

Ubidots client(TOKEN);

/****************************************
 * Pines y Periféricos
 ****************************************/
const int ledPins[] = {17, 16, 15, 4, 2}; 
const int btnPins[] = {32, 33, 25, 26};
const int RELAY_PIN = 23;
const int pinPot1 = 35;
const int LED_ESPECIAL = 2; // El LED 1 que va al pin 2

MAX6675 thermocouple(18, 5, 19); 
Stepper myStepper(2048, 13, 14, 12, 27); 
LiquidCrystal_I2C lcd(0x27, 16, 2);

unsigned long lastUpdate = 0;
float setPointVal = 35.0; 

void callback(char* topic, byte* payload, unsigned int length) {
  char p[length + 1];
  memcpy(p, payload, length);
  p[length] = '\0';
  float value = atof(p);

  if (strstr(topic, "setpoint") != NULL) {
    setPointVal = value;
    Serial.print("Nuevo SP: "); Serial.println(setPointVal);
  }
  
  if (strstr(topic, "pasos_motor") != NULL) {
    myStepper.step((int)value);
  }
}

void setup() {
  Serial.begin(115200);
  
  for(int i=0; i<5; i++) pinMode(ledPins[i], OUTPUT);
  for(int i=0; i<4; i++) pinMode(btnPins[i], INPUT);
  pinMode(RELAY_PIN, OUTPUT);
  
  analogReadResolution(12);
  analogSetAttenuation(ADC_11db);

  lcd.init();
  lcd.backlight();
  myStepper.setSpeed(12);

  client.setDebug(true); 
  client.wifiConnection(WIFINAME, WIFIPASS);
  client.begin(callback);
  
  client.ubidotsSubscribe(DEVICE_LABEL, "setpoint");
  client.ubidotsSubscribe(DEVICE_LABEL, "pasos_motor");
}

void loop() {
  if (!client.connected()) {
    client.reconnect();
    client.ubidotsSubscribe(DEVICE_LABEL, "setpoint");
    client.ubidotsSubscribe(DEVICE_LABEL, "pasos_motor");
  }

  // Motor manual (Botón 1)
  if(digitalRead(btnPins[0]) == HIGH) myStepper.step(1); 

  if (millis() - lastUpdate > 3000) {
    lastUpdate = millis();
    
    float temp = thermocouple.readCelsius();
    int adc = analogRead(pinPot1);

    // Lógica Relevador por Temperatura
    if (temp >= setPointVal) digitalWrite(RELAY_PIN, HIGH);
    else digitalWrite(RELAY_PIN, digitalRead(btnPins[3]));

    // --- NUEVA LÓGICA ADC -> LED 1 (Pin 2) ---
    // Si el potenciómetro está casi al tope (mayor a 4000)
    if (adc >= 4000) {
      digitalWrite(LED_ESPECIAL, HIGH);
    } else {
      // Si no está al tope, sigue funcionando con su botón correspondiente (Boton 4 en tu array original)
      digitalWrite(LED_ESPECIAL, digitalRead(btnPins[3])); 
    }

    // Publicar a Ubidots
    client.add("temperatura", temp);
    client.add("pot1_val", adc);
    client.ubidotsPublish(DEVICE_LABEL);

    // LCD
    lcd.setCursor(0, 0);
    lcd.print("T:"); lcd.print(temp, 1);
    lcd.print(" SP:"); lcd.print(setPointVal, 0);
    lcd.print("    ");

    lcd.setCursor(0, 1);
    lcd.print("ADC: "); lcd.print(adc);
    lcd.print("    ");
  }

  // LEDs físicos 2, 3, 4 y 5 (Pines 17, 16, 15, 4)
  // Nota: El pin 2 lo manejamos arriba con la lógica del ADC
  for(int i=0; i<4; i++) {
    if (ledPins[i] != LED_ESPECIAL) {
      digitalWrite(ledPins[i], digitalRead(btnPins[i]));
    }
  }
  
  client.loop();
}
