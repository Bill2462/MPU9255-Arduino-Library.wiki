`void Hreset()`

Performs hardware reset of the entire chip. (All registers are restored to their default values). 
Note : Call of init() function is required to use chip afterwards. 

***


`void mag_SoftRST()`
Performs software reset of the magnetometer.

***


`void gyro_RST()`

Resets gyroscope signal path. 

***


`void acc_RST()`

Resets accelerometer signal path. 


***


`void temp_RST()`

Resets temperature sensor signal path. 

***


`void SIG_COND_RST()`

Resets gyroscope signal path, accelerometer signal path and temperature sensor signal path. 
