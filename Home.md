Welcome to the PH-Probe---Acid-Dosing wiki!

#include <Wire.h>
#include <LiquidCrystal.h>

#define PHADDRESS 0x4D
LiquidCrystal lcd(8, 9, 4, 5, 6, 7); 

String pumpstatus = ( "  OFF");
float volt7 = 1.0964;
float ThermistorVoltage;
float volt10= 0.8208;
float calibrationTempC = 26;
float counter=0;
float avgRoomTempF=80.0;

void setup()
{

  lcd.begin(16, 2);
  lcd.setCursor(0,0);
  // set AREF to 1.1V wire one side of potentiometer to AREF
  // wire potentiometer center post to A2 analog in
  // wire other side of potentiometer to GRD
  analogReference(INTERNAL);
  pinMode(13,OUTPUT);
  digitalWrite(13,HIGH);
  lcd.print("Arduino PH"); // print a simple message
  lcd.setCursor(0,1);
  lcd.print("Startup");
  delay(0);
}

void loop()
{

  Wire.begin(); //connects I2C
  Serial.begin(9600);

// count each 'void loop()'
  counter++;
  if(counter == 10)
  {
    counter=0;
  }

  int sampleSize = 500;
  double avgMeasuredPH = 0;
  double avgRoomTempC = 0;
  double avgPHVolts = 0;
  double avgRoomTemperatureCompensatedMeasuredPH = 0;
  double tempAdjusted10;

  int x;
  for(x=0;x< sampleSize;x++)
  {
    double phVolt = getPHVolts();    
    tempAdjusted10 = adjustPHBasedOnTemp(10,calibrationTempC);
    double voltsPerPH = abs((volt10-volt7) / (tempAdjusted10-7));
    double realPHVolt = (volt7 - phVolt);
    double phUnits = realPHVolt / voltsPerPH;
    double measuredPH = 7 + phUnits;

    // read the input on analog pin 2 from potentiometer for temperature calc: 
    int sensorValue = analogRead(A2);
    // tempdial ranges 0 to 1023 and convert to temperature range 0 to 16.5 deg cel;
    float tempdial = sensorValue * (16.5 / 1023.0);

// Add base temp to potentiometer temp
    double roomTempC =  (tempdial)+16.5;
    double roomTempCompensatedMeasuredPH = adjustPHBasedOnTemp(measuredPH,roomTempC);
    avgMeasuredPH+=measuredPH;
    avgRoomTemperatureCompensatedMeasuredPH+=roomTempCompensatedMeasuredPH;
    avgRoomTempC+=roomTempC;
    avgPHVolts += phVolt;
  }

  avgMeasuredPH/=sampleSize;
  avgRoomTemperatureCompensatedMeasuredPH/=sampleSize;
  avgRoomTempC/=sampleSize;
  avgPHVolts/=sampleSize;
  avgRoomTempF = (avgRoomTempC * 9 / 5) + 32;

  Serial.print("avgMeasuredPH-");
  Serial.print(avgMeasuredPH,4);
  Serial.print(" roomTempCompensatedPH-");
  Serial.print(avgRoomTemperatureCompensatedMeasuredPH,4);
  Serial.print(" avgRoomtTempC-");
  Serial.print(avgRoomTempC,4);
  Serial.print(" avgPhVolts-");
  Serial.print(avgPHVolts,4);
  Serial.print(" 7CalVolts-");
  Serial.print(volt7,4);
  Serial.print(" 10CalVolts-");
  Serial.print(volt10,4);    
  Serial.print(" 10CalTempAdjusted-");
  Serial.println(tempAdjusted10,4);

  if(avgMeasuredPH > 7.75)
  {
    digitalWrite(13,LOW);
    pumpstatus = ( "  ON");
  }
  else
    if(avgMeasuredPH < 7.55)
    {
      digitalWrite(13,HIGH);
      pumpstatus = ( "  OFF");  
    }

// lcd line 1
      lcd.clear();
      lcd.setCursor(0,0);
      lcd.print("PH=");
      lcd.print(avgMeasuredPH,2);
      lcd.print("   PUMP ");
      lcd.print(counter,0);
// lcd line 2      
      lcd.setCursor(0,1);
      lcd.print("TEMPF=");
      lcd.print(avgRoomTempF,0);
      lcd.print(pumpstatus);
  
 
  delay(1000);  
}

float adjustPHBasedOnTemp(float PH, float temp)
{
  // http://www.omega.com/Green/pdf/pHbasics_REF.pdf
  // When the temperature is other than 25degC and the ph is other than 7
  // the temperature error is 0.03ph error/ph unit/10degC
  // which means error = 0.03*(ph away from 7)*(tempdiffC/10)

  float phDifference = abs(PH-7);
  float tempDifferenceC = abs(temp-25);
  float phAdjust = (0.03*phDifference)*(tempDifferenceC/10);

  if(PH>7 && temp<25)
    phAdjust=phAdjust;

  if(PH>7 && temp>25)
    phAdjust=phAdjust*-1;

  if(PH<7 && temp>25)
    phAdjust=phAdjust;

  if(PH<7 && temp<25)
    phAdjust=phAdjust*-1;

  float tempAdjustedPH = PH + phAdjust;
  return tempAdjustedPH;
}

double getPHVolts()
{
  byte ad_high;
  byte ad_low;

  Wire.requestFrom(PHADDRESS, 2);        //requests 2 bytes
  while(Wire.available() < 2);         //while two bytes to receive

  ad_high = Wire.read();           
  ad_low = Wire.read();
  double units = (ad_high * 256) + ad_low;

  double volts =  (units /4096)*3; 
  return volts;  
}
