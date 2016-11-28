So to start off we started with the calculation. As we said, the rain sensors weren't working correctly so we were using a POT sensor. 

```c++
sensorA = analogRead (A0);
sensorA = map(sensorA,0,1023,0,10);

Serial.println("SENSOR A: ");
Serial.println(sensorA);

if (sensorA > 0){
  score = sensorA*20;
  Serial.println("Score + A: ");
  Serial.println(score);
}else{
  Serial.println("NO SENSOR A");
}
delay(5);

```