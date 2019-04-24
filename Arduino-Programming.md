## Algorithm for Smoothing
```
//Pre-Setup()
float eff=0;  //efficiency, described below
const int numReadings = 100;  //the size of the "moving window" used to smooth out the efficiency readings, which aren't very useful with an on/off power switch otherwise
long int readings[numReadings];  //an array that stores the selected "window" of measurements
int readIndex=0;  //a particular element of the "window" array
long int total = 0;  //the current sum of the elements in the "window", which when divided by numReadings gives the average

//In Setup()
    for (int thisReading = 0; thisReading < numReadings; thisReading++) {
    readings[thisReading]=0;
  }

//In a function called periodically
    total=total-readings[readIndex];
    readings[readIndex]=time_interval*current/100;
    total=total+readings[readIndex];
    readIndex=readIndex+1;
    if (readIndex>=numReadings){
      readIndex=0;
    }
    eff=float(total)/float(numReadings);
```