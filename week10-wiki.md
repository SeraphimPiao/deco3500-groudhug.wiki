The pat interaction in the pillow:

Solution->Accelerometer  
Using the X, Y, and Z axis changed values to monitor the nuance displacement of the pillow surface that can be equal to detect the pat action of the user.
  
Code:  
`void loop() {
  leftButtonPressed = CircuitPlayground.leftButton();
  rightButtonPressed = CircuitPlayground.rightButton();
  if (leftButtonPressed) {
    i=1;
  } 
  if (rightButtonPressed) {
    i=0;
  } 
  while (i==1){
      X = CircuitPlayground.motionX();
      Y = CircuitPlayground.motionY();
      Z = CircuitPlayground.motionZ();
      Serial.print("X: ");
    Serial.print(X);
    Serial.print("  Y: ");
    Serial.print(Y);
    Serial.print("  Z: ");
    Serial.println(Z);
    delay(1000);
  }
}`

  
When we ran it, we found from the serial monitor that the output of the accelerometer was not what we thought, so it was difficult to detect and feedback on the small displacement flexibly and freely, so we abandoned this scheme and tried to try a better solution. We will continue to look for a more suitable sensor in the next iterations.

Another of our main functions is to determine the user's mood and feed this information to their loved ones. Initially we wanted to use AI to determine human emotions. But AI needs to learn a large number of human voice samples to give accurate judgment results. There was no API available on the market, and our project was on a tight schedule. So we decided to monitor the user's voice level to determine their emotion.
We used a microphone to monitor the user's voice level. We also use different color lights to represent different emotions.

![IMG_1984](https://user-images.githubusercontent.com/111407761/196997920-9224b68a-0362-4e67-9976-f0762acc4de8.JPG)
When the user's voice is normal and the tone of voice is calm. Then the prototype will light up green. 

![IMG_1985](https://user-images.githubusercontent.com/111407761/196997938-eb98a15a-a0c6-4674-9aa2-2dab995b6880.JPG)
When the user speaks louder than normal, then the prototype determines that the user is angry and gives a green light. 

![IMG_1983](https://user-images.githubusercontent.com/111407761/196997907-3bbb73a6-85f9-4777-a085-9b21953628c6.jpg)
When the user is depressed, they are also likely to speak in a lower voice. The blue light is on at this point.

Code:
`
//Reference:https://create.arduino.cc/projecthub/mantastka/8x-led-lighting-by-sound-16b21c
int ledPin1= 13; //Adding the LED's and sensor.
int ledPin2= 12;
int ledPin3= 11;
int ledPin4= 10;
int ledPin5= 9;
int ledPin6= 8;
int ledPin7= 7;
int ledPin8= 6;
int sensorPin= A0; //The sensor selecting as Analog pin. The Analog Pin is better for projects as this one.
int val = 0;
void setup(){
  pinMode(ledPin1, OUTPUT); //Selecting LEDs as outputs to push the results in LEDs of sound detector
  pinMode(ledPin2, OUTPUT);
  pinMode(ledPin3, OUTPUT);
  pinMode(ledPin4, OUTPUT);
  pinMode(ledPin5, OUTPUT);
  pinMode(ledPin6, OUTPUT);
  pinMode(ledPin7, OUTPUT);
  pinMode(ledPin8, OUTPUT);
  pinMode(sensorPin, INPUT); //Selecting the sensor as input to send results into Arduino
  Serial.begin (9600);
}
void loop (){
  val =analogRead(sensorPin);
  Serial.println (val);
  // when the sensor detects a signal, LED flashes
  //blue1
  if (val >= 600) {
    digitalWrite(ledPin1, HIGH); //selecting the values of LEDs to flash by detecting values of sound sensor.
  }
  else {
    digitalWrite(ledPin1, LOW);
  }
  //blue2
   if (val >= 600) {
    digitalWrite(ledPin2, HIGH);
  }
  else {
    digitalWrite(ledPin2, LOW);
  }
   //blue3
   if (val >= 650) {
    digitalWrite(ledPin3, HIGH);
  }
  else {
    digitalWrite(ledPin3, LOW);
  }
  //green1
  if (val >= 650) {
    digitalWrite(ledPin4, HIGH);
  }
  else {
    digitalWrite(ledPin4, LOW);
  }
  //green2
  if (val >= 650) {
    digitalWrite(ledPin5, HIGH);
  }
  else {
    digitalWrite(ledPin5, LOW);
  }
  //red1
  if (val >= 750) {
    digitalWrite(ledPin6, HIGH);
  }
  else {
    digitalWrite(ledPin6, LOW);
  }
  //red2
  if (val >= 750) {
    digitalWrite(ledPin7, HIGH);
  }
  else {
    digitalWrite(ledPin7, LOW);
  }
  //red3
  if (val >= 750) {
    digitalWrite(ledPin8, HIGH);
  }
  else {
    digitalWrite(ledPin8, LOW);
  }
}`

