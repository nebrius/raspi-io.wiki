Raspi-io is a Firmata API compatible library for Raspbian running on the [Raspberry Pi](http://www.raspberrypi.org/) that
can be used as an I/O plugin with [Johnny-Five](https://github.com/rwaldron/johnny-five). The API docs for this module can be
found on the [Johnny-Five Wiki](https://github.com/rwaldron/johnny-five/wiki/IO-Plugins). Raspi IO supports the Model B Rev 1, Model B Rev 2, Model A+, Model B+, and Raspberry Pi 2 Model B,p but does _not_ support the Model A.

## Installation

```
npm install raspi-io
```

## Usage

Using raspi-io inside of Johnny-Five is pretty straightforward, although does take an extra step compared to the Arduino Uno:

```JavaScript
var raspi = require('raspi-io');
var five = require('johnny-five');
var board = new five.Board({
  io: new raspi()
});

board.on('ready', function() {

  // Create an Led on pin 7 (GPIO4) on P1 and strobe it on/off
  // Optionally set the speed; defaults to 100ms
  (new five.Led('P1-7')).strobe();

});
```

The ```io``` property must be specified explicitly to differentiate from trying to control, say, an Arduino Uno that is plugged into the Raspberry Pi. Note that we specify the pin as ```"P1-7"```, not just ```7```. See the section on pins below for an explanation of the pin numbering scheme on the Raspberry Pi.

Note: This module is not intended to be used directly. If you do not want to use Johnny-Five, I recommend taking a look at [Raspi.js](https://github.com/bryan-m-hughes/raspi), which underpins this library and is a little more straightforward to use.

## Pin Mappings

The pins on the Raspberry Pi are a little complicated. There are multiple headers on some Raspberry Pis with extra pins, and the pin numbers are not consistent between Raspberry Pi board versions.

To help make it easier, you can specify pins in three ways. The first is to specify the pin by function, e.g. ```'GPIO18'```. The second way is to specify by pin number, which is specified in the form "P<header>-<pin>", e.g. ```'P1-7'```. The final way is specify the [Wiring Pi virtual pin number](http://wiringpi.com/pins/), e.g. ```7```. If you specify a number instead of a string, it is assumed to be a Wiring Pi number.

Here is a table of the pin mappings on all of the support Raspberry Pi boards.

### Model B Rev 1

#### P1 Header

<table>
<tr><th>Physical Pin</th><th>Wiring Pi Pin</th><th>Peripherals</th><th>Peripherals</th><th>Wiring Pi Pin</th><th>Physical Pin</th></tr>
<tr><td>1</td><td></td><td>3.3V</td><td>5V</td><td></td><td>2</tr></td>
<tr><td>3</td><td>8</td><td>GPIO0/SDA0</td><td>5V</td><td></td><td>4</tr></td>
<tr><td>5</td><td>9</td><td>GPIO1/SCL0</td><td>GND</td><td></td><td>6</tr></td>
<tr><td>7</td><td>7</td><td>GPIO4</td><td>GPIO14/TXD0</td><td>15</td><td>8</tr></td>
<tr><td>9</td><td></td><td>GND</td><td>GPIO15/RXD0</td><td>16</td><td>10</tr></td>
<tr><td>11</td><td>0</td><td>GPIO17</td><td>GPIO18/PWM0</td><td>1</td><td>12</tr></td>
<tr><td>13</td><td>2</td><td>GPIO21</td><td>GND</td><td></td><td>14</tr></td>
<tr><td>15</td><td>3</td><td>GPIO22</td><td>GPIO23</td><td>4</td><td>16</tr></td>
<tr><td>17</td><td></td><td>3.3V</td><td>GPIO24</td><td>5</td><td>18</tr></td>
<tr><td>19</td><td>12</td><td>GPIO10/MOSI0</td><td>GND</td><td></td><td>20</tr></td>
<tr><td>21</td><td>13</td><td>GPIO9/MISO0</td><td>GPIO25</td><td>6</td><td>22</tr></td>
<tr><td>23</td><td>14</td><td>GPIO11/SCLK0</td><td>GPIO8/CE0</td><td>10</td><td>24</tr></td>
<tr><td>25</td><td></td><td>GND</td><td>GPIO7</td><td>11</td><td>26</tr></td>
</table>

### Model B Rev 2

#### P1 Header

<table>
<tr><th>Physical Pin</th><th>Wiring Pi Pin</th><th>Peripherals</th><th>Peripherals</th><th>Wiring Pi Pin</th><th>Physical Pin</th></tr>
<tr><td>1</td><td></td><td>3.3V</td><td>5V</td><td></td><td>2</tr></td>
<tr><td>3</td><td>8</td><td>GPIO2/SDA0</td><td>5V</td><td></td><td>4</tr></td>
<tr><td>5</td><td>9</td><td>GPIO3/SCL0</td><td>GND</td><td></td><td>6</tr></td>
<tr><td>7</td><td>7</td><td>GPIO4</td><td>GPIO14/TXD0</td><td>15</td><td>8</tr></td>
<tr><td>9</td><td></td><td>GND</td><td>GPIO15/RXD0</td><td>16</td><td>10</tr></td>
<tr><td>11</td><td>0</td><td>GPIO17</td><td>GPIO18/PWM0</td><td>1</td><td>12</tr></td>
<tr><td>13</td><td>2</td><td>GPIO27</td><td>GND</td><td></td><td>14</tr></td>
<tr><td>15</td><td>3</td><td>GPIO22</td><td>GPIO23</td><td>4</td><td>16</tr></td>
<tr><td>17</td><td></td><td>3.3V</td><td>GPIO24</td><td>5</td><td>18</tr></td>
<tr><td>19</td><td>12</td><td>GPIO10/MOSI0</td><td>GND</td><td></td><td>20</tr></td>
<tr><td>21</td><td>13</td><td>GPIO9/MISO0</td><td>GPIO25</td><td>6</td><td>22</tr></td>
<tr><td>23</td><td>14</td><td>GPIO11/SCLK0</td><td>GPIO8/CE0</td><td>10</td><td>24</tr></td>
<tr><td>25</td><td></td><td>GND</td><td>GPIO7</td><td>11</td><td>26</tr></td>
</table>

#### P5 Header

<table>
<tr><th>Physical Pin</th><th>Wiring Pi Pin</th><th>Peripherals</th><th>Peripherals</th><th>Wiring Pi Pin</th><th>Physical Pin</th></tr>
<tr><td>1</td><td></td><td>5V</td><td>3.3V</td><td></td><td>2</tr></td>
<tr><td>3</td><td>17</td><td>GPIO28</td><td>GPIO29</td><td>18</td><td>4</tr></td>
<tr><td>5</td><td>19</td><td>GPIO30</td><td>GPIO31</td><td>20</td><td>6</tr></td>
<tr><td>7</td><td></td><td>GND</td><td>GND</td><td></td><td>8<tr></td>
</table>

### Model A+/B+/Raspberry Pi 2

#### P1 Header

<table>
<tr><th>Physical Pin</th><th>Wiring Pi Pin</th><th>Peripherals</th><th>Peripherals</th><th>Wiring Pi Pin</th><th>Physical Pin</th></tr>
<tr><td>1</td><td></td><td>3.3V</td><td>5V</td><td></td><td>2</tr></td>
<tr><td>3</td><td>8</td><td>GPIO2/SDA0</td><td>5V</td><td></td><td>4</tr></td>
<tr><td>5</td><td>9</td><td>GPIO3/SCL0</td><td>GND</td><td></td><td>6</tr></td>
<tr><td>7</td><td>7</td><td>GPIO4</td><td>GPIO14/TXD0</td><td>15</td><td>8</tr></td>
<tr><td>9</td><td></td><td>GND</td><td>GPIO15/RXD0</td><td>16</td><td>10</tr></td>
<tr><td>11</td><td>0</td><td>GPIO17</td><td>GPIO18/PWM0</td><td>1</td><td>12</tr></td>
<tr><td>13</td><td>2</td><td>GPIO27</td><td>GND</td><td></td><td>14</tr></td>
<tr><td>15</td><td>3</td><td>GPIO22</td><td>GPIO23</td><td>4</td><td>16</tr></td>
<tr><td>17</td><td></td><td>3.3V</td><td>GPIO24</td><td>5</td><td>18</tr></td>
<tr><td>19</td><td>12</td><td>GPIO10/MOSI0</td><td>GND</td><td></td><td>20</tr></td>
<tr><td>21</td><td>13</td><td>GPIO9/MISO0</td><td>GPIO25</td><td>6</td><td>22</tr></td>
<tr><td>23</td><td>14</td><td>GPIO11/SCLK0</td><td>GPIO8/CE0</td><td>10</td><td>24</tr></td>
<tr><td>25</td><td></td><td>GND</td><td>GPIO7/CE1</td><td>11</td><td>26</tr></td>
<tr><td>27</td><td></td><td>ID_SD</td><td>ID_SC</td><td></td><td>28</tr></td>
<tr><td>29</td><td>21</td><td>GPIO5</td><td>GND</td><td></td><td>30</tr></td>
<tr><td>31</td><td>22</td><td>GPIO6</td><td>GPIO12/PWM0</td><td>26</td><td>32</tr></td>
<tr><td>33</td><td>23</td><td>GPIO13</td><td>GND</td><td></td><td>34</tr></td>
<tr><td>35</td><td>24</td><td>GPIO19/MISO1/PWM1</td><td>GPIO16</td><td>27</td><td>36</tr></td>
<tr><td>37</td><td>25</td><td>GPIO26</td><td>GPIO20/MOSI1</td><td>28</td><td>38</tr></td>
<tr><td>39</td><td></td><td>GND</td><td>GPIO21/SCLK1</td><td>29</td><td>40</tr></td>
</table>