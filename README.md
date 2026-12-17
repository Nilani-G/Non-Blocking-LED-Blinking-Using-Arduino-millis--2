
const int yellowLED = 8;
const int redLED = 5;

unsigned long previousYellow = 0;
unsigned long previousRed = 0;

const unsigned long yellowInterval = 1000;
const unsigned long redInterval = 2000;

bool yellowState = LOW;
bool redState = LOW;

void setup() {
  pinMode(yellowLED, OUTPUT);
  pinMode(redLED, OUTPUT);
}

void loop() {
  unsigned long currentMillis = millis();

  // Yellow LED timer
  if (currentMillis - previousYellow >= yellowInterval) {
    previousYellow = currentMillis;
    yellowState = !yellowState;
    digitalWrite(yellowLED, yellowState);
  }

  // Red LED timer
  if (currentMillis - previousRed >= redInterval) {
    previousRed = currentMillis;
    redState = !redState;
    digitalWrite(redLED, redState);
  }
}
