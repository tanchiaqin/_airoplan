// =========================================================================
// Project: AIRO-PLAN Dual-Mode Delivery Robot (Basic Challenge Final Code)
// Controller: Raspberry Pi Pico W + Cytron Robo Pico / Maker Pi Pico
// Communication: Built-in Classic Bluetooth (SerialBT) + Wi-Fi Web Remote
// Color Sensor: GY-31 (TCS3200) -> OUT=GP26, S2=GP27, S3=GP28 (S0=3V3, S1=GND)
// Line Sensors: Dual LM358 IR Sensors (GP3 = Left, GP17 = Right)
// Scoop Servo: GP12 (90 deg = Rest/Up, 30 deg = Scoop/Down)
// =========================================================================

#include <Servo.h>
#include <SerialBT.h>
#include <WiFi.h>
#include <WebServer.h>

// ================= PHONE HOTSPOT CREDENTIALS =================
const char* WIFI_SSID = "Qin phone";
const char* WIFI_PASS = "CHIAQIN0709";
// =============================================================

WebServer server(80);
bool webServerStarted = false;

// Motor Driver Pins
const int M1A = 8;
const int M1B = 9;
const int M2A = 10;
const int M2B = 11;

// IR Line Sensor Pins
const int LEFT_IR_PIN  = 3;
const int RIGHT_IR_PIN = 17;

// GY-31 (TCS3200) Color Sensor Pins (S0 tied to 3V3, S1 tied to GND -> 20% scaling)
const int TCS_OUT = 28;
const int TCS_S2  = 27;
const int TCS_S3  = 26;

// Scoop Servo Pin
const int SERVO_PIN = 12;

// PWM Speed Configuration
const int MOTOR_SPEED_PERCENT = 40;
const int MOTOR_PWM = (MOTOR_SPEED_PERCENT * 255L) / 100;
const int TURN_PWM  = (60 * 255L) / 100;
const int MAX_PWM   = 255;

const bool INVERT_LEFT_MOTOR  = false;
const bool INVERT_RIGHT_MOTOR = false;

const int BLACK = HIGH;
const int WHITE = LOW;

// Color Definitions
enum Color {
  UNKNOWN,
  RED,    // Ball 1
  BLUE,   // Ball 2
  GREEN   // Ball 3
};

Color targetColor = UNKNOWN;
int targetBallNumber = 0;  // 1 = Red, 2 = Blue, 3 = Green

// Scoop Servo Angles
Servo scoopServo;
const int SERVO_REST_ANGLE  = 90;
const int SERVO_SCOOP_ANGLE = 0;

// Operating Modes
enum Mode {
  MANUAL,
  AUTO
};

Mode currentMode = MANUAL;

// Basic Challenge Auto States
enum AutoState {
  FOLLOW_LINE,
  CHECK_JUNCTION,
  TARGET_FOUND
};

AutoState autoState = FOLLOW_LINE;

// Wireless Control Variables
char activeCommand = 'S';
unsigned long lastCommandTime = 0;
const unsigned long COMMAND_TIMEOUT = 400;

// Line Following & Junction Counting Variables
int leftIRValue  = LOW;
int rightIRValue = LOW;

char lastTurn = 'F';
int junctionCount = 0;

// ================= SHARED COMMAND HANDLER =================
void executeCommand(char command) {
  if (command == '\n' || command == '\r' || command == ' ') return;

  command = toupper(command);
  activeCommand = command;
  lastCommandTime = millis();

  // M7 ('7') toggles between MANUAL and AUTO mode
  if (command == '7') {
    stopMotors();
    activeCommand = 'S';

    if (currentMode == MANUAL) {
      targetColor = UNKNOWN;
      targetBallNumber = 0;
      junctionCount = 0;
      lastTurn = 'F';
      autoState = FOLLOW_LINE;
      currentMode = AUTO;
      Serial.println("=== M7 Pressed: Switched to AUTO MODE ===");
    } else {
      currentMode = MANUAL;
      Serial.println("=== M7 Pressed: Switched to MANUAL MODE ===");
    }
  }
  else if (command == 'A') {
    stopMotors();
    targetColor = UNKNOWN;
    targetBallNumber = 0;
    junctionCount = 0;
    lastTurn = 'F';
    autoState = FOLLOW_LINE;
    currentMode = AUTO;
    activeCommand = 'S';
    Serial.println("=== AUTO MODE STARTED ===");
  } 
  else if (command == 'M') {
    stopMotors();
    currentMode = MANUAL;
    activeCommand = 'S';
    Serial.println("=== MANUAL MODE ACTIVE ===");
  }
  else if ((command == 'U' || command == '5') && currentMode == MANUAL) {
    releaseBall();
    Serial.println("Scoop: UP (Release)");
  }
  else if ((command == 'D' || command == '6') && currentMode == MANUAL) {
    scoopBall();
    Serial.println("Scoop: DOWN (Scoop)");
  }
}

// ================= WI-FI WEB CONTROLLER =================
const char HTML_PAGE[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
  <title>AIRO-PLAN Controller</title>
  <style>
    body { font-family: Arial, sans-serif; text-align: center; background: #121212; color: #fff; margin: 0; padding: 15px; }
    h2 { margin-bottom: 10px; color: #4fc3f7; }
    .grid { display: grid; grid-template-columns: repeat(3, 95px); gap: 12px; justify-content: center; margin: 20px auto; }
    button { height: 75px; font-size: 18px; font-weight: bold; border: none; border-radius: 12px; background: #263238; color: white; touch-action: manipulation; }
    button:active { background: #0288d1; transform: scale(0.96); }
    .row { display: flex; gap: 12px; justify-content: center; margin: 12px auto; }
    .wide { width: 145px; height: 60px; font-size: 16px; }
    .auto { background: #2e7d32; }
    .manual { background: #ef6c00; }
    .scoop { background: #5e35b1; }
  </style>
</head>
<body>
  <h2>AIRO-PLAN Control</h2>
  <div class="row">
    <button class="wide auto" onclick="sendOnce('A')">AUTO (A)</button>
    <button class="wide manual" onclick="sendOnce('M')">MANUAL (M)</button>
  </div>
  <div class="grid">
    <div></div>
    <button ontouchstart="startHold('1')" ontouchend="stopHold()" onmousedown="startHold('1')" onmouseup="stopHold()">FORWARD</button>
    <div></div>
    <button ontouchstart="startHold('3')" ontouchend="stopHold()" onmousedown="startHold('3')" onmouseup="stopHold()">LEFT</button>
    <button onclick="sendOnce('S')" style="background:#c62828;">STOP</button>
    <button ontouchstart="startHold('4')" ontouchend="stopHold()" onmousedown="startHold('4')" onmouseup="stopHold()">RIGHT</button>
    <div></div>
    <button ontouchstart="startHold('2')" ontouchend="stopHold()" onmousedown="startHold('2')" onmouseup="stopHold()">BACK</button>
    <div></div>
  </div>
  <div class="row">
    <button class="wide scoop" onclick="sendOnce('5')">SCOOP UP (5)</button>
    <button class="wide scoop" onclick="sendOnce('6')">SCOOP DOWN (6)</button>
  </div>
  <script>
    let holdTimer = null;
    function sendOnce(cmd) { fetch('/cmd?c=' + cmd).catch(()=>{}); }
    function startHold(cmd) {
      sendOnce(cmd);
      clearInterval(holdTimer);
      holdTimer = setInterval(() => sendOnce(cmd), 150);
    }
    function stopHold() {
      clearInterval(holdTimer);
      sendOnce('S');
    }
  </script>
</body>
</html>
)rawliteral";

void handleRoot() { server.send(200, "text/html", HTML_PAGE); }
void handleCmd() {
  if (server.hasArg("c") && server.arg("c").length() > 0) {
    executeCommand(server.arg("c").charAt(0));
  }
  server.send(200, "text/plain", "OK");
}

void setup() {
  Serial.begin(115200);
  pinMode(LED_BUILTIN, OUTPUT);

  // Initialize Motor Pins
  pinMode(M1A, OUTPUT);
  pinMode(M1B, OUTPUT);
  pinMode(M2A, OUTPUT);
  pinMode(M2B, OUTPUT);
  stopMotors();

  // Initialize IR Sensor Pins
  pinMode(LEFT_IR_PIN, INPUT);
  pinMode(RIGHT_IR_PIN, INPUT);

  // Initialize GY-31 (TCS3200) Color Sensor Pins (GP26=OUT, GP27=S2, GP28=S3)
  pinMode(TCS_S2, OUTPUT);
  pinMode(TCS_S3, OUTPUT);
  pinMode(TCS_OUT, INPUT);

  // Initialize Scoop Servo
  scoopServo.attach(SERVO_PIN, 500, 2500);
  releaseBall();

  // Start Classic Bluetooth
  SerialBT.setName("AIRO-PLAN AIROST");
  SerialBT.begin(115200);

  // Start Wi-Fi in background
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASS);

  Serial.println("AIRO-PLAN Final System Ready (GY-31 on GP26/27/28)!");
}

void loop() {
  static unsigned long lastBlink = 0;
  if (millis() - lastBlink > 500) {
    lastBlink = millis();
    digitalWrite(LED_BUILTIN, !digitalRead(LED_BUILTIN));
  }

  if (WiFi.status() == WL_CONNECTED) {
    if (!webServerStarted) {
      server.on("/", handleRoot);
      server.on("/cmd", handleCmd);
      server.begin();
      webServerStarted = true;
      Serial.print("Wi-Fi Connected! URL: http://");
      Serial.println(WiFi.localIP());
    }
    server.handleClient();
  }

  readBluetooth();

  if (currentMode == MANUAL) {
    manualMode();
  } else if (currentMode == AUTO) {
    autoMode();
  }
}

// ================= BLUETOOTH RECEIVING =================
void readBluetooth() {
  while (SerialBT.available() > 0) {
    char c = toupper((char)SerialBT.read());

    if (c == 'M') {
      delay(5);
      if (SerialBT.available() > 0) {
        char nextChar = SerialBT.read();
        if (nextChar >= '1' && nextChar <= '7') {
          executeCommand(nextChar);
          continue;
        }
      }
      executeCommand('M');
    } else {
      executeCommand(c);
    }
  }
}

// ================= MOTOR & SERVO CONTROL =================
void setLeftMotor(int speed) {
  speed = constrain(speed, -MAX_PWM, MAX_PWM);
  if (INVERT_LEFT_MOTOR) speed = -speed;
  analogWrite(M1A, speed > 0 ? speed : 0);
  analogWrite(M1B, speed < 0 ? -speed : 0);
}

void setRightMotor(int speed) {
  speed = constrain(speed, -MAX_PWM, MAX_PWM);
  if (INVERT_RIGHT_MOTOR) speed = -speed;
  analogWrite(M2A, speed > 0 ? speed : 0);
  analogWrite(M2B, speed < 0 ? -speed : 0);
}

void moveForward()  { setLeftMotor(MOTOR_PWM);  setRightMotor(MOTOR_PWM); }
void moveBackward() { setLeftMotor(-MOTOR_PWM); setRightMotor(-MOTOR_PWM); }
void turnLeft()     { setLeftMotor(-TURN_PWM);  setRightMotor(TURN_PWM); }
void turnRight()    { setLeftMotor(TURN_PWM);   setRightMotor(-TURN_PWM); }
void stopMotors()   { setLeftMotor(0);          setRightMotor(0); }

void scoopBall()    { scoopServo.write(SERVO_SCOOP_ANGLE); }
void releaseBall()  { scoopServo.write(SERVO_REST_ANGLE); }

// ================= MANUAL MODE (M1-M4 / 1-4) =================
void manualMode() {
  if (millis() - lastCommandTime > COMMAND_TIMEOUT) {
    stopMotors();
    activeCommand = 'S';
    return;
  }

  switch (activeCommand) {
    case '1':
    case 'F':
      moveForward();
      break;

    case '2':
    case 'B':
moveBackward();
break;
case '3':
case 'L':
turnLeft();
break;
case '4':
case 'R':
turnRight();
break;
default:
stopMotors();
break;
}
}
// ================= GY-31 (TCS3200) COLOR DETECTION =================

// Replace these with your sensor's readings over WHITE paper
// (Run calibrateWhite() in setup() or print raw values once to set them)
unsigned long whiteRed   = 55;
unsigned long whiteGreen = 52;
unsigned long whiteBlue  = 42;

unsigned long readChannelPulse(uint8_t s2State, uint8_t s3State) {
  digitalWrite(TCS_S2, s2State);
  digitalWrite(TCS_S3, s3State);
  delayMicroseconds(150);  // Let filter switch settle

  unsigned long sum = 0;
  for (int i = 0; i < 4; i++) {
    unsigned long p = pulseIn(TCS_OUT, LOW, 25000);
    if (p == 0) return 0;  // Timeout / too dark
    sum += p;
  }
  return sum / 4;
}

// Optional: Call this once in setup() while sensor is over white paper
void calibrateWhite() {
  unsigned long r = readChannelPulse(LOW, LOW);
  unsigned long g = readChannelPulse(HIGH, HIGH);
  unsigned long b = readChannelPulse(LOW, HIGH);

  if (r > 0 && g > 0 && b > 0) {
    whiteRed   = r;
    whiteGreen = g;
    whiteBlue  = b;
  }
}

Color readDetectedColor() {
  // 1. Read averaged pulses for each filter
  unsigned long redPulse   = readChannelPulse(LOW, LOW);
  unsigned long greenPulse = readChannelPulse(HIGH, HIGH);
  unsigned long bluePulse  = readChannelPulse(LOW, HIGH);

  // 2. Ignore timeout
  if (redPulse == 0 || greenPulse == 0 || bluePulse == 0) {
    return UNKNOWN;
  }

  // 3. Ignore black / very low light (tightened from 200 to 150)
  if (redPulse > 150 && greenPulse > 150 && bluePulse > 150) {
    return UNKNOWN;
  }

  // 4. Normalize against white paper (100 = same brightness as white paper)
  unsigned long normR = (redPulse   * 100UL) / whiteRed;
  unsigned long normG = (greenPulse * 100UL) / whiteGreen;
  unsigned long normB = (bluePulse  * 100UL) / whiteBlue;

  // 5. Find strongest (lowest pulse) and weakest (highest pulse) normalized channels
  unsigned long minNorm = normR;
  unsigned long maxNorm = normR;

  if (normG < minNorm) minNorm = normG;
  if (normB < minNorm) minNorm = normB;

  if (normG > maxNorm) maxNorm = normG;
  if (normB > maxNorm) maxNorm = normB;

  // 6. Ignore WHITE or GRAY (all 3 normalized channels within 35% of each other)
  if (maxNorm * 100UL <= minNorm * 135UL) {
    return UNKNOWN;
  }

  // 7. Detect RED (at least 22% stronger than Green and Blue)
  if (redPulse < 150 &&
      normR * 100UL <= normG * 78UL &&
      normR * 100UL <= normB * 78UL) {
    return RED;
  }

  // 8. Detect GREEN (at least 22% stronger than Red and Blue)
  if (greenPulse < 150 &&
      normG * 100UL <= normR * 78UL &&
      normG * 100UL <= normB * 78UL) {
    return GREEN;
  }

  // 9. Detect BLUE (at least 22% stronger than Red and Green)
  if (bluePulse < 150 &&
      normB * 100UL <= normR * 78UL &&
      normB * 100UL <= normG * 78UL) {
    return BLUE;
  }

  return UNKNOWN;
}

void scanColorWhileDriving() {
  if (targetColor != UNKNOWN) return;

  static Color previousColor = UNKNOWN;
  static int sameColorCount = 0;

  Color c = readDetectedColor();

  if (c == UNKNOWN) {
    previousColor = UNKNOWN;
    sameColorCount = 0;
    return;
  }

  if (c == previousColor) {
    sameColorCount++;
  } else {
    previousColor = c;
    sameColorCount = 1;
  }

  // Require 4 consecutive matches while moving to avoid false triggers
  if (sameColorCount < 4) return;

  targetColor = c;

  if (c == RED) {
    targetBallNumber = 1;
    Serial.println("GY-31 = RED -> Target: Ball 1");
  } else if (c == BLUE) {
    targetBallNumber = 2;
    Serial.println("GY-31 = BLUE -> Target: Ball 2");
  } else if (c == GREEN) {
    targetBallNumber = 3;
    Serial.println("GY-31 = GREEN -> Target: Ball 3");
  }

  sameColorCount = 0;
}

// ================= AUTO MODE (BASIC CHALLENGE) =================
void autoMode() {
leftIRValue  = digitalRead(LEFT_IR_PIN);
rightIRValue = digitalRead(RIGHT_IR_PIN);
scanColorWhileDriving();
switch (autoState) {
case FOLLOW_LINE:
if (leftIRValue == BLACK || rightIRValue == BLACK) {
delay(50);
leftIRValue  = digitalRead(LEFT_IR_PIN);
rightIRValue = digitalRead(RIGHT_IR_PIN);
}
if (leftIRValue == WHITE && rightIRValue == WHITE) {
lastTurn = 'F';
moveForward();
}
else if (leftIRValue == BLACK && rightIRValue == WHITE) {
lastTurn = 'L';
turnLeft();
}
else if (leftIRValue == WHITE && rightIRValue == BLACK) {
lastTurn = 'R';
turnRight();
}
else {
stopMotors();
if (targetBallNumber == 0) {
targetBallNumber = 1;
Serial.println("No color detected -> Defaulting target to Ball 1");
}
autoState = CHECK_JUNCTION;
}
break;
case CHECK_JUNCTION:
junctionCount++;
Serial.print("Junction: ");
Serial.print(junctionCount);
Serial.print(" / Target: ");
Serial.println(targetBallNumber);
if (junctionCount >= targetBallNumber) {
autoState = TARGET_FOUND;
} else {
moveForward();
delay(1000);
autoState = FOLLOW_LINE;
}
break;
case TARGET_FOUND:
stopMotors();
Serial.println("Target T-Junction Reached -> Switching to MANUAL");
currentMode = MANUAL;
activeCommand = 'S';
break;
}
}

/*<FollowUp>
Once you upload this finalized code and test it with your GY-31 sensor wired to GP26/27/28, let me know:
* *Whether the GY-31 detects your Red, Blue, and Green papers accurately* in the Serial Monitor or if any pulse threshold needs slight tuning
</FollowUp>*/
