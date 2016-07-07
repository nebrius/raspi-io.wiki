The pins on the Raspberry Pi are a little complicated. There are multiple headers on some Raspberry Pis with extra pins, and the pin numbers are not consistent between Raspberry Pi board versions.

To help make it easier, you can specify pins in three ways. The first is to specify the pin by function, e.g. ```'GPIO18'```. The second way is to specify by pin number, which is specified in the form "P[header]-[pin]", e.g. ```'P1-7'```. The final way is specify the [Wiring Pi virtual pin number](http://wiringpi.com/pins/), e.g. ```7```.

_Note:_ If you specify a number instead of a string, it is assumed to be a Wiring Pi number.

_Note:_ Each pin is given a peripheral name, and is one of a few possibilities:

|Name          |Peripheral|Description                                                 |
|--------------|----------|------------------------------------------------------------|
|GPIO<em>x</em>|GPIO      |General Purpose IO port _x_                                 |
|PWM<em>x</em> |PWM       |Pulse Width Modulator port _x_                              |
|TXD<em>x</em> |UART      |Serial port _x_ transmit pin                                |
|RXD<em>x</em> |UART      |Serial port _x_ receive pin                                 |
|SDA<em>x</em> |I2C       |Inter-Integrated Circuit port _x_ data pin                  |
|SCL<em>x</em> |I2C       |Inter-Integrated Circuit port _x_ clock pin                 |
|MOSI<em>x</em>|SPI       |Serial Peripheral Interface port _x_ Master Out/Slave In pin|
|MISO<em>x</em>|SPI       |Serial Peripheral Interface port _x_ Master In/Slave Out pin|
|SCLK<em>x</em>|SPI       |Serial Peripheral Interface port _x_ Clock pin              |
|CE<em>x</em>  |SPI       |Serial Peripheral Interface port _x_ Chip Enable pin        |

Here is a table of the pin mappings on all of the support Raspberry Pi boards.

### Model B Rev 1

#### P1 Header

<table>
<tr><th>Physical Pin</th><th>Wiring Pi Pin</th><th>Peripherals</th><th>|</th><th>Peripherals</th><th>Wiring Pi Pin</th><th>Physical Pin</th></tr>
<tr><td>P1-1</td><td></td><td>3.3V</td><td>|</td><td>5V</td><td></td><td>P1-2</tr></td>
<tr><td>P1-3</td><td></td><td>SDA0</td><td>|</td><td>5V</td><td></td><td>P1-4</tr></td>
<tr><td>P1-5</td><td></td><td>SCL0</td><td>|</td><td>GND</td><td></td><td>P1-6</tr></td>
<tr><td>P1-7</td><td>7</td><td>GPIO4</td><td>|</td><td>GPIO14/TXD0</td><td>15</td><td>P1-8</tr></td>
<tr><td>P1-9</td><td></td><td>GND</td><td>|</td><td>GPIO15/RXD0</td><td>16</td><td>P1-10</tr></td>
<tr><td>P1-11</td><td>0</td><td>GPIO17</td><td>|</td><td>GPIO18/PWM0</td><td>1</td><td>P1-12</tr></td>
<tr><td>P1-13</td><td>2</td><td>GPIO21</td><td>|</td><td>GND</td><td></td><td>P1-14</tr></td>
<tr><td>P1-15</td><td>3</td><td>GPIO22</td><td>|</td><td>GPIO23</td><td>4</td><td>P1-16</tr></td>
<tr><td>P1-17</td><td></td><td>3.3V</td><td>|</td><td>GPIO24</td><td>5</td><td>P1-18</tr></td>
<tr><td>P1-19</td><td>12</td><td>GPIO10/MOSI0</td><td>|</td><td>GND</td><td></td><td>P1-20</tr></td>
<tr><td>P1-21</td><td>13</td><td>GPIO9/MISO0</td><td>|</td><td>GPIO25</td><td>6</td><td>P1-22</tr></td>
<tr><td>P1-23</td><td>14</td><td>GPIO11/SCLK0</td><td>|</td><td>GPIO8/CE0</td><td>10</td><td>P1-24</tr></td>
<tr><td>P1-25</td><td></td><td>GND</td><td>|</td><td>GPIO7</td><td>11</td><td>P1-26</tr></td>
</table>

### Model B Rev 2

#### P1 Header

<table>
<tr><th>Physical Pin</th><th>Wiring Pi Pin</th><th>Peripherals</th><th>|</th><th>Peripherals</th><th>Wiring Pi Pin</th><th>Physical Pin</th></tr>
<tr><td>P1-1</td><td></td><td>3.3V</td><td>|</td><td>5V</td><td></td><td>P1-2</tr></td>
<tr><td>P1-3</td><td></td><td>SDA0</td><td>|</td><td>5V</td><td></td><td>P1-4</tr></td>
<tr><td>P1-5</td><td></td><td>SCL0</td><td>|</td><td>GND</td><td></td><td>P1-6</tr></td>
<tr><td>P1-7</td><td>7</td><td>GPIO4</td><td>|</td><td>GPIO14/TXD0</td><td>15</td><td>P1-8</tr></td>
<tr><td>P1-9</td><td></td><td>GND</td><td>|</td><td>GPIO15/RXD0</td><td>16</td><td>P1-10</tr></td>
<tr><td>P1-11</td><td>0</td><td>GPIO17</td><td>|</td><td>GPIO18/PWM0</td><td>1</td><td>P1-12</tr></td>
<tr><td>P1-13</td><td>2</td><td>GPIO27</td><td>|</td><td>GND</td><td></td><td>P1-14</tr></td>
<tr><td>P1-15</td><td>3</td><td>GPIO22</td><td>|</td><td>GPIO23</td><td>4</td><td>P1-16</tr></td>
<tr><td>P1-17</td><td></td><td>3.3V</td><td>|</td><td>GPIO24</td><td>5</td><td>P1-18</tr></td>
<tr><td>P1-19</td><td>12</td><td>GPIO10/MOSI0</td><td>|</td><td>GND</td><td></td><td>P1-20</tr></td>
<tr><td>P1-21</td><td>13</td><td>GPIO9/MISO0</td><td>|</td><td>GPIO25</td><td>6</td><td>P1-22</tr></td>
<tr><td>P1-23</td><td>14</td><td>GPIO11/SCLK0</td><td>|</td><td>GPIO8/CE0</td><td>10</td><td>P1-24</tr></td>
<tr><td>P1-25</td><td></td><td>GND</td><td>|</td><td>GPIO7</td><td>11</td><td>P1-26</tr></td>
</table>

#### P5 Header

<table>
<tr><th>Physical Pin</th><th>Wiring Pi Pin</th><th>Peripherals</th><th>|</th><th>Peripherals</th><th>Wiring Pi Pin</th><th>Physical Pin</th></tr>
<tr><td>P5-1</td><td></td><td>5V</td><td>|</td><td>3.3V</td><td></td><td>P5-2</tr></td>
<tr><td>P5-3</td><td>17</td><td>GPIO28</td><td>|</td><td>GPIO29</td><td>18</td><td>P5-4</tr></td>
<tr><td>P5-5</td><td>19</td><td>GPIO30</td><td>|</td><td>GPIO31</td><td>20</td><td>P5-6</tr></td>
<tr><td>P5-7</td><td></td><td>GND</td><td>|</td><td>GND</td><td></td><td>P5-8<tr></td>
</table>

### Model A+/B+/Raspberry Pi 2/Raspberry Pi 3/Raspberry Pi Zero

#### P1 Header

<table>
<tr><th>Physical Pin</th><th>Wiring Pi Pin</th><th>Peripherals</th><th>|</th><th>Peripherals</th><th>Wiring Pi Pin</th><th>Physical Pin</th></tr>
<tr><td>P1-1</td><td></td><td>3.3V</td><td>|</td><td>5V</td><td></td><td>P1-2</tr></td>
<tr><td>P1-3</td><td></td><td>SDA0</td><td>|</td><td>5V</td><td></td><td>P1-4</tr></td>
<tr><td>P1-5</td><td></td><td>SCL0</td><td>|</td><td>GND</td><td></td><td>P1-6</tr></td>
<tr><td>P1-7</td><td>7</td><td>GPIO4</td><td>|</td><td>GPIO14/TXD0</td><td>15</td><td>P1-8</tr></td>
<tr><td>P1-9</td><td></td><td>GND</td><td>|</td><td>GPIO15/RXD0</td><td>16</td><td>P1-10</tr></td>
<tr><td>P1-11</td><td>0</td><td>GPIO17</td><td>|</td><td>GPIO18/PWM0</td><td>1</td><td>P1-12</tr></td>
<tr><td>P1-13</td><td>2</td><td>GPIO27</td><td>|</td><td>GND</td><td></td><td>P1-14</tr></td>
<tr><td>P1-15</td><td>3</td><td>GPIO22</td><td>|</td><td>GPIO23</td><td>4</td><td>P1-16</tr></td>
<tr><td>P1-17</td><td></td><td>3.3V</td><td>|</td><td>GPIO24</td><td>5</td><td>P1-18</tr></td>
<tr><td>P1-19</td><td>12</td><td>GPIO10/MOSI0</td><td>|</td><td>GND</td><td></td><td>P1-20</tr></td>
<tr><td>P1-21</td><td>13</td><td>GPIO9/MISO0</td><td>|</td><td>GPIO25</td><td>6</td><td>P1-22</tr></td>
<tr><td>P1-23</td><td>14</td><td>GPIO11/SCLK0</td><td>|</td><td>GPIO8/CE0</td><td>10</td><td>P1-24</tr></td>
<tr><td>P1-25</td><td></td><td>GND</td><td>|</td><td>GPIO7/CE1</td><td>11</td><td>P1-26</tr></td>
<tr><td>P1-27</td><td></td><td>Do Not Connect</td><td>|</td><td>Do Not Connect</td><td></td><td>P1-28</tr></td>
<tr><td>P1-29</td><td>21</td><td>GPIO5</td><td>|</td><td>GND</td><td></td><td>P1-30</tr></td>
<tr><td>P1-31</td><td>22</td><td>GPIO6</td><td>|</td><td>GPIO12/PWM0</td><td>26</td><td>P1-32</tr></td>
<tr><td>P1-33</td><td>23</td><td>GPIO13/PWM1</td><td>|</td><td>GND</td><td></td><td>P1-34</tr></td>
<tr><td>P1-35</td><td>24</td><td>GPIO19/MISO1/PWM1</td><td>|</td><td>GPIO16</td><td>27</td><td>P1-36</tr></td>
<tr><td>P1-37</td><td>25</td><td>GPIO26</td><td>|</td><td>GPIO20/MOSI1</td><td>28</td><td>P1-38</tr></td>
<tr><td>P1-39</td><td></td><td>GND</td><td>|</td><td>GPIO21/SCLK1</td><td>29</td><td>P1-40</tr></td>
</table>