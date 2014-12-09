Welcome to the raspi-io wiki!

# Pin Mappings

Pin mappings in the Raspberry Pi are somewhat complex due to differences in the pinouts between the different versions. raspi-io uses the pin numbering scheme from [Wiring Pi](http://wiringpi.com/pins/) as the base scheme, and also allows you to specify pins based on their physical location, e.g. "P1-7", or by function, e.g. "GPIO18". Here is a table of the pin mappings on all of the support Raspberry Pi boards.

## Model B Rev 1

### P1
<table>
<tr><th>Physical Pin</th><th>Wiring Pi Pin</th><th>Supported Functions</th><th>Supported Functions</th><th>Wiring Pi Pin</th><th>Physical Pin</th></tr>
<tr><td>1</td><td></td><td>3.3V</td><td>5V</td><td></td><td>2</tr></td>
<tr><td>3</td><td>8</td><td>GPIO0/SDA</td><td>5V</td><td></td><td>4</tr></td>
<tr><td>5</td><td>9</td><td>GPIO1/SCL</td><td>GND</td><td></td><td>6</tr></td>
<tr><td>7</td><td>7</td><td>GPIO4</td><td>GPIO14/TXD</td><td>15</td><td>8</tr></td>
<tr><td>9</td><td></td><td>GND</td><td>GPIO15/RXD</td><td>16</td><td>10</tr></td>
<tr><td>11</td><td>0</td><td>GPIO17</td><td>GPIO18/PWM0</td><td>1</td><td>12</tr></td>
<tr><td>13</td><td>2</td><td>GPIO21</td><td>GND</td><td></td><td>14</tr></td>
<tr><td>15</td><td>3</td><td>GPIO22</td><td>GPIO23</td><td>4</td><td>16</tr></td>
<tr><td>17</td><td></td><td>3.3V</td><td>GPIO24</td><td>5</td><td>18</tr></td>
<tr><td>19</td><td>12</td><td>GPIO10/MOSI</td><td>GND</td><td></td><td>20</tr></td>
<tr><td>21</td><td>13</td><td>GPIO9/MISO</td><td>GPIO25</td><td>6</td><td>22</tr></td>
<tr><td>23</td><td>14</td><td>GPIO11/SCLK</td><td>GPIO8/CE0</td><td>10</td><td>24</tr></td>
<tr><td>25</td><td></td><td>GND</td><td>GPIO9/CE1</td><td>11</td><td>26</tr></td>
</table>