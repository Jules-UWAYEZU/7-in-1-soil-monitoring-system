# 7-in-1-soil-monitoring-system
IoT based system to monitor soil  parameters using 7 in 1 and esp32 
/*
   ESP32 7-in-1 Soil Monitoring Dashboard
   Manufacturer @Jules ft Ali

   MAX485 -> ESP32

   RO  -> GPIO16
   DI  -> GPIO17
   DE  -> GPIO4
   RE  -> GPIO4
   VCC -> 5V
   GND -> GND
*/

#include <WiFi.h>
#include <WebServer.h>

HardwareSerial RS485(2);

// ================= RS485 PINS =================
#define RXD2 16
#define TXD2 17
#define DE_RE 4

// ================= WIFI AP =================
const char* ssid = "SoilMonitor";
const char* password = "12345678";

WebServer server(80);

// ================= SENSOR COMMANDS =================
const byte tempCmd[] = {0x01,0x03,0x00,0x13,0x00,0x01,0x75,0xCF};
const byte moisCmd[] = {0x01,0x03,0x00,0x12,0x00,0x01,0x24,0x0F};
const byte ecCmd[]   = {0x01,0x03,0x00,0x15,0x00,0x01,0x95,0xCE};
const byte phCmd[]   = {0x01,0x03,0x00,0x06,0x00,0x01,0x64,0x0B};
const byte nCmd[]    = {0x01,0x03,0x00,0x1E,0x00,0x01,0xE4,0x0C};
const byte pCmd[]    = {0x01,0x03,0x00,0x1F,0x00,0x01,0xB5,0xCC};
const byte kCmd[]    = {0x01,0x03,0x00,0x20,0x00,0x01,0x85,0xC0};

// ================= VARIABLES =================
byte response[20];

float moisture = 0;
float temperature = 0;
float ph = 0;

int ec = 0;
int nitrogen = 0;
int phosphorous = 0;
int potassium = 0;

// =====================================================

void setup() {

  Serial.begin(115200);
  delay(1000);

  Serial.println("SYSTEM STARTING...");

  // RS485 SERIAL
  RS485.begin(9600, SERIAL_8N1, RXD2, TXD2);

  // RS485 CONTROL
  pinMode(DE_RE, OUTPUT);
  digitalWrite(DE_RE, LOW);

  // START WIFI ACCESS POINT
  WiFi.mode(WIFI_AP);

  bool result = WiFi.softAP(ssid, password);

  if(result){
    Serial.println("WiFi AP Started");
    Serial.print("IP Address: ");
    Serial.println(WiFi.softAPIP());
  }
  else{
    Serial.println("WiFi Failed!");
  }

  // WEB ROUTES
  server.on("/", handleRoot);
  server.on("/data", handleData);

  server.begin();

  Serial.println("Web Server Started");
}

// =====================================================

void loop() {

  server.handleClient();

  moisture = readSensor(moisCmd, sizeof(moisCmd)) / 10.0;
  delay(100);

  temperature = readSensor(tempCmd, sizeof(tempCmd)) / 10.0;
  delay(100);

  ec = readSensor(ecCmd, sizeof(ecCmd));
  delay(100);

  ph = readSensor(phCmd, sizeof(phCmd)) / 10.0;
  delay(100);

  nitrogen = readSensor(nCmd, sizeof(nCmd));
  delay(100);

  phosphorous = readSensor(pCmd, sizeof(pCmd));
  delay(100);

  potassium = readSensor(kCmd, sizeof(kCmd));
  delay(100);

  Serial.println("======================");
  Serial.print("Moisture: ");
  Serial.println(moisture);

  Serial.print("Temperature: ");
  Serial.println(temperature);

  Serial.print("pH: ");
  Serial.println(ph);

  Serial.print("EC: ");
  Serial.println(ec);

  Serial.print("Nitrogen: ");
  Serial.println(nitrogen);

  Serial.print("Phosphorous: ");
  Serial.println(phosphorous);

  Serial.print("Potassium: ");
  Serial.println(potassium);

  delay(1000);
}

// =====================================================

uint16_t readSensor(const byte *cmd, byte len) {

  while (RS485.available()) {
    RS485.read();
  }

  // TRANSMIT MODE
  digitalWrite(DE_RE, HIGH);
  delay(2);

  RS485.write(cmd, len);
  RS485.flush();

  // RECEIVE MODE
  digitalWrite(DE_RE, LOW);

  unsigned long start = millis();
  byte index = 0;

  while (millis() - start < 1000) {

    if (RS485.available()) {

      response[index++] = RS485.read();

      if (index >= 7) {
        break;
      }
    }
  }

  if(index >= 7){

    return (response[3] << 8) | response[4];
  }

  Serial.println("NO RESPONSE FROM SENSOR");

  return 0;
}

// =====================================================

void handleData() {

  String json = "{";

  json += "\"moisture\":" + String(moisture,1) + ",";
  json += "\"temperature\":" + String(temperature,1) + ",";
  json += "\"ph\":" + String(ph,1) + ",";
  json += "\"ec\":" + String(ec) + ",";
  json += "\"nitrogen\":" + String(nitrogen) + ",";
  json += "\"phosphorous\":" + String(phosphorous) + ",";
  json += "\"potassium\":" + String(potassium);

  json += "}";

  server.send(200, "application/json", json);
}

// =====================================================

void handleRoot() {

String page = R"rawliteral(

<!DOCTYPE html>
<html>

<head>

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Soil Monitoring Dashboard</title>

<style>

body{
  margin:0;
  padding:0;
  font-family:Arial;
  background:#f4fff4;
  color:#145214;
}

.header{
  background:#1c8c3a;
  color:white;
  padding:20px;
  text-align:center;
  font-size:28px;
  font-weight:bold;
}

.container{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:20px;
  padding:20px;
  padding-bottom:100px;
}

.card{
  background:white;
  border-radius:20px;
  padding:25px;
  text-align:center;
  box-shadow:0 4px 12px rgba(0,0,0,0.1);
  border:2px solid #d8f5d8;
}

.label{
  font-size:20px;
  margin-bottom:10px;
  color:#1c8c3a;
}

.value{
  font-size:34px;
  font-weight:bold;
}

.footer{
  position:fixed;
  bottom:0;
  left:0;
  width:100%;
  background:#1c8c3a;
  color:white;
  text-align:center;
  padding:14px;
  font-size:16px;
  font-weight:bold;
  box-shadow:0 -2px 8px rgba(0,0,0,0.2);
}

</style>

</head>

<body>

<div class="header">

BAM AGRO-VET  IoT
</div>

<div class="container">

<div class="card">
<div class="label">Moisture</div>
<div class="value" id="moisture">0</div>
</div>

<div class="card">
<div class="label">Temperature</div>
<div class="value" id="temperature">0</div>
</div>

<div class="card">
<div class="label">pH</div>
<div class="value" id="ph">0</div>
</div>

<div class="card">
<div class="label">EC</div>
<div class="value" id="ec">0</div>
</div>

<div class="card">
<div class="label">Nitrogen</div>
<div class="value" id="nitrogen">0</div>
</div>

<div class="card">
<div class="label">Phosphorous</div>
<div class="value" id="phosphorous">0</div>
</div>

<div class="card">
<div class="label">Potassium</div>
<div class="value" id="potassium">0</div>
</div>

</div>

<div class="footer">
SMART COMPOST MONITOR SYSTEM
</div>

<script>

function updateData(){

fetch('/data')
.then(response => response.json())
.then(data => {

document.getElementById('moisture').innerHTML =
data.moisture + " %";

document.getElementById('temperature').innerHTML =
data.temperature + " °C";

document.getElementById('ph').innerHTML =
data.ph;

document.getElementById('ec').innerHTML =
data.ec + " us/cm";

document.getElementById('nitrogen').innerHTML =
data.nitrogen + " mg/kg";

document.getElementById('phosphorous').innerHTML =
data.phosphorous + " mg/kg";

document.getElementById('potassium').innerHTML =
data.potassium + " mg/kg";

});

}

setInterval(updateData,1000);

updateData();

</script>

</body>
</html>

)rawliteral";

server.send(200, "text/html", page);

}
