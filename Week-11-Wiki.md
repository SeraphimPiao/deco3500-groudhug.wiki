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

However, in our internal test, it is found that when the value interval of the light sensor is set in a wide range, the feedback may be triggered in advance when the tapping action is not completely applied, and the vibration feedback is not satisfactory when tapping continuously, which can not achieve the feedback effect of vibrate-stop-vibrate. But if the interval setting is small, there is a situation where feedback cannot be triggered. And the light sensor is affected by the ambient light, we can not find a suitable range of sensor values. In addition, when the user lies on the pillow will block the light sensor, which will cause false touches. After trying to solve the above problems to no avail, we had to start looking for the next sensor.

Through our previous experience in making prototypes, we came up with the idea of using ultrasonic distance sensors. When the user taps the pillow, the distance between the hand and the pillow will become closer. The vibration sensor will then start working. This fits our requirements very well. At the same time the distance sensor is not easily affected by changes in the environment. So we finally found the right sensor.
![IMG_1982 2](https://user-images.githubusercontent.com/111407761/196991626-99023457-c445-41b1-8412-9f25b4e70472.JPG)

Code:  




