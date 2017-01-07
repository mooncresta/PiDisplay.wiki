To help debugging and allow the i2c interface to be used within Python we can install “python-smbus” and “i2c-tools”
sudo apt-get update
sudo apt-get install -y python-smbus i2c-tools

`pi@piclock:~ $ sudo i2cdetect -y 1`
     `0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f`
`00:          -- -- -- -- -- -- -- -- -- -- -- -- --`
`10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --`
`20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --`
`30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --`
`40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --`
`50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --`
`60: -- -- -- -- -- -- -- -- UU -- -- -- -- -- -- --`
`70: -- -- -- -- -- -- -- --`

To set RTC

https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/set-rtc-time
