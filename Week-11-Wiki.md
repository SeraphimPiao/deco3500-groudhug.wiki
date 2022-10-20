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

