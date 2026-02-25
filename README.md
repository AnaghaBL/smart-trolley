# smart-trolley
Autonomous Smart Trolley project
#include <SoftwareSerial.h>
#include <Servo.h>

// Bluetooth module
SoftwareSerial BT(10, 11); // RX, TX

// Motor pins
#define ENA 6   // Right motors PWM
#define IN3 4   // Right motor input 1
#define IN4 5   // Right motor input 2

#define ENB 7   // Left motors PWM
#define IN1 2   // Left motor input 1
#define IN2 3   // Left motor input 2

// Ultrasonic pins
#define TRIG 8
#define ECHO 9

// Servo pin
#define SERVO_PIN 12

// Objects
Servo myServo;
char command;
long duration;
int distance;

// -------- Function Prototypes --------
void moveForward(int speed);
void moveBackward(int speed);
void turnLeft(int speed);
void turnRight(int speed);
void stopMotors();
int getDistance();
void autoAvoid();

void setup() {
  pinMode(ENA, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  pinMode(ENB, OUTPUT);
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);

  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);

  myServo.attach(SERVO_PIN);
  myServo.write(90); // center

  BT.begin(9600);
  Serial.begin(9600);

  stopMotors();
}

void loop() {
  if (BT.available()) {
    command = BT.read();
    Serial.println(command);

    switch (command) {
      case 'F': moveBackward(200); break;  // 🔄 swapped
      case 'B': moveForward(200); break;   // 🔄 swapped
      case 'L': turnLeft(200); break;
      case 'R': turnRight(200); break;
      case 'S': stopMotors(); break;
      case 'A': autoAvoid(); break;  // Auto mode
    }
  }
}

// -------- Motor Functions --------
void moveForward(int speed) {
  analogWrite(ENA, speed);
  analogWrite(ENB, speed);

  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
}

void moveBackward(int speed) {
  analogWrite(ENA, speed);
  analogWrite(ENB, speed);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
}

void turnLeft(int speed) {
  analogWrite(ENA, speed);
  analogWrite(ENB, speed);

  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
}

void turnRight(int speed) {
  analogWrite(ENA, speed);
  analogWrite(ENB, speed);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
}

void stopMotors() {
  analogWrite(ENA, 0);
  analogWrite(ENB, 0);

  // fully stop by disabling direction pins
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}

// -------- Ultrasonic Functions --------
int getDistance() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  duration = pulseIn(ECHO, HIGH, 20000);
  if (duration == 0) return -1;

  return duration * 0.034 / 2;
}

// -------- Auto Avoid Function --------
void autoAvoid() {
  moveForward(180);
  distance = getDistance();

  if (distance > 0 && distance < 15) {
    stopMotors();
    delay(200);

    // Look left
    myServo.write(150);
    delay(500);
    int leftDist = getDistance();

    // Look right
    myServo.write(30);
    delay(500);
    int rightDist = getDistance();

    myServo.write(90); // center again

    if (leftDist > rightDist) {
      turnLeft(180);
      delay(600);
    } else {
      turnRight(180);
      delay(600);
    }
    stopMotors();
  }
}
