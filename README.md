# Task 10 - Build Motion Detection System

## Objective
To understand motion detection using a PIR sensor with Arduino UNO and control an LED based on motion sensing.

---

## Components Used
- Arduino UNO
- PIR Motion Sensor
- LED
- Jumper Wires
- Wokwi Simulator

---

## Tools Used
- Arduino IDE
- Wokwi Simulator

---

## Arduino Code

```cpp
int pirPin = 2;
int ledPin = 13;

void setup() {

  pinMode(pirPin, INPUT);
  pinMode(ledPin, OUTPUT);

  Serial.begin(9600);
}

void loop() {

  int motion = digitalRead(pirPin);

  if (motion == HIGH) {

    digitalWrite(ledPin, HIGH);

    Serial.println("Motion Detected!");

  } else {

    digitalWrite(ledPin, LOW);

    Serial.println("No Motion");
  }

  delay(1000);
}
```

---

## Output

When motion is detected:
Motion Detected!

When no motion is detected:
No Motion

---

## Learning Outcome
- Learned how PIR motion sensors work
- Understood digital input handling in Arduino
- Controlled LED based on sensor output
- Improved IoT and embedded systems knowledge

---

## Result
Successfully built and simulated a motion detection system using a PIR sensor and Arduino UNO.
