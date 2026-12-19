[JuicePassProxy](https://github.com/JuiceRescue/juicepassproxy) as a Home Assistant ~~add-on~~ app.

This project is **NOT** affiliated with JuicePassProxy or the JuiceRescue Organization - this is an unofficial ~~add-on~~ app.

# Installing the app

[![Open your Home Assistant instance and show the add app repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fjaydeethree%2Fhassio-juicepassproxy)

Or manually add this repository to Home Assistant to install this app:

* Go to Settings > Apps > Install App in Home Assistant
* Open the menu (three dots in the upper-right) and choose "Repositories"
* Enter `https://github.com/jaydeethree/hassio-juicepassproxy` into the text box and click the Add button
* Close the "Repositories" window and install the JuicePassProxy app.

# Using the app

To start, read [the JuicePassProxy README](https://github.com/JuiceRescue/juicepassproxy) to learn more about the project and what it's capable of. JuicePassProxy provides three different modes of operation - while the UDPC mode is easiest to set up, it should only be used as a last resort because it's significantly less reliable than the other options. It is strongly recommended that you use either DNS spoofing or NAT since those modes are more reliable.

Most JuicePassProxy options are exposed in this app's configuration page. If you need more information about what an option does, please check [the JuicePassProxy README](https://github.com/JuiceRescue/juicepassproxy).

If you are using DNS spoofing or NAT to redirect traffic then the following configuration is recommended:

* Ignore EnelX: True
* Update UDPC: False
* Juicebox ID: The serial number of your Juicebox. If you don't know the serial number you can telnet into your Juicebox on port 2000 and run the command `get email.name_address` to retrieve it. Yes, really - `get email.name_address` is how you get the serial number.
  * Note: Home Assistant hides this option by default, so you need to enable "Show unused optional configuration options" to see it.

If you use Home Assistant's built-in MQTT broker app (such as Mosquitto), MQTT connection settings are discovered automatically. If you use an external MQTT broker, enable "Show unused optional configuration options" and configure the MQTT options manually.

Older JuiceBox firmware (protocol v07) may send traffic on UDP port `8042` instead of `8047` (for example, `jbv1.emotorwerks.com:8042`). If you are using DNS spoofing with one of these units, change the host port in this app's **Network** configuration from `8047` to `8042` (or forward UDP `8042` to Home Assistant port `8047` if using NAT).

# Setting up NAT redirection

Instructions for setting up NAT redirection for different router platforms are below. Feel free to send PRs to add instructions for your router platform.

**All instructions below use 192.168.2.111 as the IP of the JuiceBox and 192.168.1.222 as the IP of Home Assistant (where this app is running). You will need to change these to match your actual JuiceBox and Home Assistant IPs.**

## OPNSense

* Go to Firewall > NAT > Destination NAT and create a new rule. **"Interface" should be the network interface that your JuiceBox is connected to.** The rest of the options should be configured like this:
  ![port forward](https://raw.githubusercontent.com/jaydeethree/hassio-juicepassproxy/refs/heads/main/images/opnsense1.png)
* Now go to Firewall > NAT > Source NAT and create a new rule. **"Interface" should be the network interface that your JuiceBox is connected to.** The rest of the options should be configured like this:
  ![outbound](https://raw.githubusercontent.com/jaydeethree/hassio-juicepassproxy/refs/heads/main/images/opnsense2.png)

Don't forget to apply the changes!
