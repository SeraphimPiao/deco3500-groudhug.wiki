![微信图片_20221020231653](https://user-images.githubusercontent.com/111935242/196959110-e5a5dafa-2ddf-48d6-93a8-bd4331048977.jpg)  
After the accelerometer, we chose the touch sensor to achieve our tap interaction. Although the touch range of the touch sensor is very limited, it is a far cry from the full surface interaction in our concept. But it is enough to be used as a test solution in the interactive prototype.


![微信图片_202210181428332](https://user-images.githubusercontent.com/90046643/196457368-d4c727f8-1147-4b24-908b-119a58a881ed.jpg)
At the same time, we cooperate with the servo motor to generate vibration feedback. The reason for choosing the servo motor is that we think that the vibration of the rotor motor owned by the laboratory is a little weak and can not reach the vibration we need.

Code:  

`void loop() {
   currentState = digitalRead(SENSOR_PIN);
   if(currentState == HIGH){
   Serial.println("The sensor is touched");
   count=999;
     for(pos<0||count>0;pos<=180;pos++){
      Myservo.write(180);
      count--;
       }
     for(count<-1000;pos>=0;pos--){
      Myservo.write(0);
      count++;
      delay(15);
        }
  }`

The code is modified on the basis of the code from: https://create.arduino.cc/projecthub/akshayjoseph666/servo-motor-interface-with-arduino-uno-9693ad

However, we find that the rotation of the servo motor takes time to start, which leads to the delay of feedback. At the same time, the touch sensor has a problem with the accuracy of the touch, which requires a large area of contact to be effective, which may lead to test failure. So we finally overturned the plan completely.

![微信图片_202210181428333](https://user-images.githubusercontent.com/90046643/196457527-efb40feb-8446-4e9e-8673-59437304b226.jpg)
So we chose to use the light sensor instead of the touch sensor. The light sensor can respond to the interaction in an interval, and when the palm taps, it obscures the incoming light from the light sensor, so the light sensor outputs data to trigger feedback. At the same time, we reused the rotor motor.
Code:  

`void loop()
{
  int sensorValue = analogRead(sensorPin);
  Serial.println(sensorValue);
  if( sensorValue < sensorAmbient + thresholdMargin)
  {
    digitalWrite(motorPin, HIGH);  
  }
  else
  {
    digitalWrite(motorPin, LOW);  
  }  
}`

The code is from: https://techzeero.com/arduino-tutorials/vibration-motor-with-arduino/

However, in our internal test, it is found that when the value interval of the light sensor is set in a wide range, the feedback may be triggered in advance when the tapping action is not completely applied, and the vibration feedback is not satisfactory when tapping continuously, which can not achieve the feedback effect of vibrate-stop-vibrate. But if the interval setting is small, there is a situation where feedback cannot be triggered. And the light sensor is affected by the ambient light, we can not find a suitable range of sensor values. In addition, when the user lies on the pillow will block the light sensor, which will cause false touches. After trying to solve the above problems to no avail, we had to start looking for the next sensor.

Through our previous experience in making prototypes, we came up with the idea of using ultrasonic distance sensors. When the user taps the pillow, the distance between the hand and the pillow will become closer. The vibration sensor will then start working. This fits our requirements very well. At the same time the distance sensor is not easily affected by changes in the environment. So we finally found the right sensor.
![IMG_1982 2](https://user-images.githubusercontent.com/111407761/196991626-99023457-c445-41b1-8412-9f25b4e70472.JPG)
We chose to connect four motors in series, which is the most shocking connection we have found through practice.

Code:
`//Dynamic Innovator
const int trigPin = 9;
const int echoPin = 10;
const int buzzer = 11;
const int ledPin = 13;
// defines variables
long duration;
int distance;
int safetyDistance;
void setup() {
pinMode(trigPin, OUTPUT); // Sets the trigPin as an Output
pinMode(echoPin, INPUT); // Sets the echoPin as an Input
pinMode(buzzer, OUTPUT);
pinMode(ledPin, OUTPUT);
Serial.begin(9600); // Starts the serial communication
}
void loop() {
// Clears the trigPin
digitalWrite(trigPin, LOW);
delayMicroseconds(2);
// Sets the trigPin on HIGH state for 10 micro seconds
digitalWrite(trigPin, HIGH);
delayMicroseconds(10);
digitalWrite(trigPin, LOW);
// Reads the echoPin, returns the sound wave travel time in microseconds
duration = pulseIn(echoPin, HIGH);
// Calculating the distance
distance= duration*0.034/2;
safetyDistance = distance;
if (safetyDistance <= 20
){ // Enter the Distance
  digitalWrite(buzzer, HIGH);
  digitalWrite(ledPin, HIGH);
  delay(20);
}
else{
  digitalWrite(buzzer, LOW);
  digitalWrite(ledPin, LOW);
  delay(20);
}
// Prints the distance on the Serial Monitor
Serial.println(distance);
}`




