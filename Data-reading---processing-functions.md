## Functions 

`void read_acc()`

Reads raw data from the accelerometer. 

***


`void read_gyro()`

Reads raw data from the gyroscope.


***


`void read_mag()`

Reads raw data from the magnetomter.

***


`int16_t read_temp()`

Reads and returns raw temperature data from the internal temperature sensor. 
(Experimental). 


## Public variables
Raw data from the sensors are stored in public variables : 

For acceleration in X, Y and Z axis : 
```
int16_t ax
int16_t ay
int16_t az
```

***

For angular velocity in X, Y and Z axis :
```
int16_t gx
int16_t gy
int16_t gz
```

***
For magnetic flux density in X, Y and Z axis :
```
int16_t mx
int16_t my
int16_t mz
````
