Using a Raspberry Pi for robotics can take a fair amount of work to get set up properly. This document will walk you through installing and configuring everything you need to use node-serialport or Raspi IO with Johnny-Five.

## Installing the OS

There are a variety of Operating System's to choose from for the Raspberry Pi, but Raspbian is the only OS that is officially supported by Raspi IO.  Other OS's have been made to work, but be forewarned that you may have to work through a lot of issues on your own first. For more information on other OSes, take a look at [issue #24](https://github.com/nebrius/raspi-io/issues/24).

The preferred method for installing Raspbian is to use [Pi Bakery](http://www.pibakery.org/). Pi Bakery allows you to do things like enable SSH at startup and specify the WiFi network to connect to. This avoids the chicken-and-egg problem of needing to log in to a Raspberry Pi to configuring the network, but being unable to log in to the Raspberry Pi because it's not connected to the network.

The recommended Pi Bakery recipe for NodeBots looks like:

![Pi Bakery Recipe](recipe.png)

With this recipe, you will need to configure the following sections:

- WiFi
    - If your Raspberry Pi does not support WiFi, or you don't intend to use WiFi, remove the WiFi block
    - Otherwise, add your WiFi network information here
- Hostname
    - I like to give my Raspberry Pi's a descriptive hostname, e.g. `aquarium-controller`, so that I can easily identify when inspecting devices on the network.
- Password
    - For security reasons, you should not leave this as the default. You can read more details why [here](https://www.raspberrypi.org/blog/a-security-update-for-raspbian-pixel/)

The other sections can be left as-is. They enable certain hardware peripherals, and enable the SSH server so we can connect to it remotely later.

You will be asked to choose between Raspbian Full and Raspbian Lite. I prefer Raspbian Lite myself, as NodeBots are not typically connected to a monitor and so you don't need the GUI. However, if you need the GUI, then install Raspbian Full.

You can also [download the above recipe](recipe.xml) to jump start your custom recipe. For more details on using Pi Bakery, be sure to [check out their documentation](http://www.pibakery.org/docs/index.html).

## Connecting to the Raspberry Pi for the first time

Most of the time, we want to run the Raspberry Pi "headless," aka not connected to a monitor, mouse, and keyboard. There is some initial setup work that needs to be done, and it is usually recommended to connect to a monitor, mouse, and keyboard for the first boot to do this work. It can be done without though, and this document will describe both approaches.

**Warning:** the Pi Bakery recipe above includes a command to reboot the Pi once it's done starting up, but it doesn't usually work for me. You will need to reboot the pi before the password, hostname, etc takes effect. I usually unplug the power and plug it back in to force a reboot at this stage, since we can't log in to it yet.

### Method 1, using a monitor

Note: the default username for Raspbian is "pi", and the default password is "raspberry".

Connect the following to your Raspberry Pi:

- Connect a monitor using an HDMI cable
    - If you're monitor does not support HDMI, you may be able to buy an adapter
- Connect a USB keyboard
- Connect an Ethernet cable that is connected to the Internet if you do not have a WiFi enabled Raspberry Pi

Once everything is connected, connect power to the Raspberry Pi to turn it on.

### Method 2, using SSH

If you don't have easy access to an external monitor and keyboard, it is possible to set the Raspberry Pi by connecting using SSH the first time.

#### OS X

Connect power to the Raspberry Pi to turn it on (don't connect Ethernet just yet). Watch the ACT LED (aka activity light). Once this stops flashing, that means the Raspberry Pi has finished booting up.

Go into System Preferences->Sharing and configure your computer to share Internet from WiFi to your Ethernet adapter, and then click the check box next to Internet Sharing on the left to turn it on.

Now connect the Ethernet cable between your Raspberry Pi and Laptop. If you have a new Macbook, Macbook Air, or newer Macbook Pro, you will need to get a USB/USB C/Thunderbolt to Ethernet adapter (Apple sells these).

The Rapsberry Pi should now have an IP address obtained from your computer. To find out what address it obtained, run

```
cat /var/db/dhcpd_leases
```

This will print out all IP addresses your computer has given out. Note that deleting this file will cause all devices to be issued new IP addresses. The output should look like this:

```
{
	name=my-rpi
	ip_address=192.168.2.2
	hw_address=1,b8:27:eb:ca:58:ee
	identifier=1,b8:27:eb:ca:58:ee
	lease=0x56f61490
}
```

The IP address should always be either 192.168.2.2 or 192.168.3.2, unless you have used Internet Sharing for other devices. Now you can connect to the Raspberry Pi by running:

```
ssh pi@<IP address from above>
```

#### Linux and Windows

The steps for Linux and Windows should be similar to the OS X instructions, but replacing the OS X specific steps with equivalent steps for your OS. If you figure out how to do it, let me know by filing an issue so I can add it to the wiki!

## Installing other dependencies

There are a few things that need to be installed before Raspi IO will work. If you are running the full version of Raspbian, these should all be installed. If you are running the lite version, however, you will need to install these first:

```
sudo apt-get install git wiringpi
```

If you are unsure if these are installed or not, go ahead and run the above command. It doesn't hurt anything if they're already installed!

## Installing Node.js

Now that we are connected to the device, it's time to install Node.js! We are going to use the [NodeSource Ubuntu packages](https://github.com/nodesource/distributions#debinstall) to install Node.js. You will need to choose which release of Node.js to install. For details on Node.js releases and version numbering, check out the [Node.js LTS documentation](https://github.com/nodejs/LTS). Generally speaking, you can choose between a Long Term Support (LTS) release, or a non-LTS release. LTS versions are more stable and recommended for production use, and is recommended for NodeBots.

As of this writing, the current LTS version is version 6.x, so we will use that in this section, however version 8.x will transition to LTS soon. The first step is to tell Raspbian about NodeSource' packages:

```
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
```

Note the `8` in the URL. If you wish to use a different version, see the [NodeSource installation instructions](https://github.com/nodesource/distributions#debinstall).

Next, install Node.js with:

```
sudo apt-get install -y nodejs
```

Once Node.js is installed, run `node -v` and `npm -v` to verify that they were installed properly.

It is technically possible to install Node.js using nvm as well, but this method is not recommended for NodeBots because Raspi IO requires installing as non-root, but running as root. This confuses nvm, which modifies the path and symlinks things in a user specific way. This means you have to do a fair amount of manual work to get everything linked correctly. As such, nvm is not supported by Raspi IO.

## Installing node-serialport only

If you are using [node-serialport](https://github.com/EmergingTechnologyAdvisors/node-serialport/) independent of Johnny-Five and Raspi IO, the final step is to install it with npm. In a project folder somewhere (e.g. `~/documents/hello_world`), run

```
npm install serialport
```

After this step, you're done and can stop reading here!

## Installing Johnny-Five and Raspi IO for the first time

Now it's time to install Johnny-Five and Raspi IO for the first time! In a project folder somewhere (e.g. `~/documents/hello_world`), run

```
npm install johnny-five raspi-io
```

This will download the modules, compile all native modules (there are several), and modify a few of Raspbian's configuration files. If there are any issues, please file an issue and let us know.

IMPORTANT: Once you are done installing Raspi IO for the first time, make sure you reboot _before_ you run any code! This reboot is not necessary for subsequent installs of Raspi IO

## Blinking an LED

Whew, now that all that's done, it's time to run some code! Paste the following code into a file called `index.js` in the project folder.

```
const raspi = require('raspi-io');
const five = require('johnny-five');
const board = new five.Board({
  io: new raspi()
});

board.on('ready', () => {
  // Create an Led on pin 7 on header P1 (GPIO4) and strobe it on/off
  const led = new five.Led('P1-7');
  led.strobe(500);
});
```

Now, run `sudo node index.js` and you should see the ACT LED flashing twice a second! Note that `sudo` is _always_ required when running Raspi IO code.
