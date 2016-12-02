## SpiDev and Python-dev

Install Python-dev
```
sudo apt-get install python-dev 
```

Now we need to enable the SPI communication on our Raspberry Pi, which is pretty straight forward. Just head to the following link and follow its steps: http://www.raspberrypi-spy.co.uk/2014/08/enabling-the-spi-interface-on-the-raspberry-pi/

After you have successfully restarted your Raspberry Pi, type in:
```
cd ~
git clone https://github.com/Gadgetoid/py-spidev
cd py-spidev/
sudo python setup.py install
```
