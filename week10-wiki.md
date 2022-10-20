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

  
When we ran it, we found from the serial monitor that the output of the accelerometer was not what we thought, so it was difficult to detect and feedback on the small displacement flexibly and freely, so we abandoned this scheme and tried to try a better solution. 
