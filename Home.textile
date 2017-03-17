Welcome to the Bluetooth-LED wiki!
Welcome to the Bluetooth-LED wiki!
So my project is a combination of Bluetooth and light sensor to control a LED. 
The key idea is using an manual controlled LED light to turn off a light controlled LED.
For light control, I use photocell as sensor. So when there is no light, which means it is dark, the LED will turn on and when it is light, the LED will turn off. This can be applied to street lights, light house and other area to save electricity and energy. However, if I want to turn the LED off when it is dark, how to achieve this goal?
So the bluetooth can be used to turn off that LED. However, alternatively, I will use another LED to add light to that photocell so that the photocell can have less resistance so the light-controlled LED will turn off.
Here is the Arduino code that you can look at:
Bluetooth: 
`int ledPin = 13;
String readString;

void setup() {
  Serial.begin(9600);
  pinMode(ledPin, OUTPUT); 
}

void loop() {
  while (Serial.available()) {
    delay(3);  
    char c = Serial.read();
    readString += c; 
  }
  if (readString.length() >0) {
    Serial.println(readString);
    if (readString == "on")     
    {
      digitalWrite(ledPin, HIGH);
    }
    if (readString == "off")
    {
      digitalWrite(ledPin, LOW);
    }
    readString="";
  } 
}`
photocell:
`nt sensorPin=A5;
int lightPin=3;
int sensorValue=0;
float voltage=0;
void setup(){
  pinMode(sensorPin,INPUT);
  pinMode(lightPin,OUTPUT);
}
  void loop(){
   sensorValue = analogRead(sensorPin);
   voltage = sensorValue * (5.0/1023.0);
  if(voltage>4.5){
    digitalWrite(lightPin,LOW);
  }
  if(voltage<4.0){
    digitalWrite(lightPin,HIGH);
  }
  
  }`