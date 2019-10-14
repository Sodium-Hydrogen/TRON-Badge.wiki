### The badge has two interfaces, UART and I2C. These modes can be accessed via the top switch on the badge.
#### UART ####
The bus pirate has a UART bridge mode that can be activated. The badge communicates at 9600 baud and uses 3.3v serial logic. Hiz UART will not work. <br>
- Once entered into a live bridge mode the only way to exit it to reset the bus pirate by disconnecting power.
#### I2C ####
The badge pols the identity disk for updates over the i2c bus which you can monitor and inject using the bus pirates i2c mode. The setting don't matter the default will work. Once here you can see a live feed of the data between the badge and identity disk as well as send your own commands.