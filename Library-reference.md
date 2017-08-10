Library References : 

**Clases**

`MPU9255`

Main sensor class. 

-------------------------------------

**Public Functions**


`void init()`

Initializes the sensors and sets default settings :
* Gyro scale : +- 250 dps
* Acc sclae  : +- 2g

`void set_acc_scale(unsigned char scale)`

Function that sets accelerometer scale. 

Valid arguments :
* 1 -> +-2g (default value)
* 2 -> +-4g
* 3 -> +-8g
* 4 -> +-16g

`void set_gyro_scale(unsigned char scale)`

Sets accelerometer scale. 

Valid arguments :
* 1 -> +-250  dps (default value)
* 2 -> +-500  dps
* 3 -> +-1000 dps
* 4 -> +-2000 dps


`void read_acc()`

Reads data from the accelerometer. 


`void read_gyro()`

Reads data from the gyroscope.


`void read_mag()`


Reads data from the magnetometer. 


`int16_t get_ax()`

Returns  raw acceleration data from accelerometer. (X axis) 

`int16_t get_ay()`

Returns  raw acceleration data from accelerometer. (y axis) 

`int16_t get_az()`

Returns  raw acceleration data from accelerometer. (Z axis) 

`int16_t get_gx()`

Returns raw rotation data from gyroscope. (X axis)

`int16_t get_gy()`

Returns raw rotation data from gyroscope. (Y axis)

`int16_t get_gz()`

Returns raw rotation data from gyroscope. (Z axis)

`int16_t get_mx()`

Returns raw magnetic flux density data from magnetometer. (X axis)

`int16_t get_my()`

Returns raw magnetic flux density data from magnetometer. (Y axis)

`int16_t get_mz()`

Returns raw magnetic flux density data from magnetometer. (Z axis)

---------------------------

**Private Functions**

`uint8_t read(uint8_t address, uint8_t subAddress)`

Reads one byte from register (subAdress) in device (adress)

`void write(uint8_t address, uint8_t subAddress, uint8_t data)`

Writes one byte of data (data) to register (subAdress) in device (adress)
