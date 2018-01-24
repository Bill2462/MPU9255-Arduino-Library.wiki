`void init()`

Initializes the chip.

***

`void set_acc_scale(unsigned char scale)`

Sets accelerometer scale.

Valid arguments :

- 1 -> +-2g (default value)
- 2 -> +-4g (1g = 9.8 m/s^2) 
- 3 -> +-8g
- 4 -> +-16g

***

`void set_gyro_scale(unsigned char scale)`

Sets gyroscope scale.

Valid arguments :

- 1 -> +-250 dps (default value)
- 2 -> +-500 dps (degrees per second)
- 3 -> +-1000 dps
- 4 -> +-2000 dps
