# Script configuration

The script has multiple configuration functions to enable integrations. The `config_script` is not optional and must be configured.

These functions can be re-executed to change the configuration or you can edit the configuration files manually. The configuration files are located in the following folder:

```
/srv/7d2dsrv/config
```

For details and manual instructions on each of these functions check the wiki.

| Command | Description | Wiki page |
| ------- | ----------- | --------- |
| Configuration and installation: |||
| `config_script` | Configures the script, enables the systemd services and installs the wine prefix. | Wiki: [[Script configuration]] |
| `config_discord` | Configures discord integration. | Wiki: [[Discord configuration]] |
| `config_email` | Configures email integration. Due to postfix configuration files being in /etc this has to be executed as root. | Wiki: [[Email configuration]] |

-------------------------

# Game specific tweaks

After the installation finishes configure your 7 Days to Die Dedicated Server serverconfig.xml file. You also need to change the path for `UserDataFolder` and `SaveGameFolder` as follows:

```xml
<property name="UserDataFolder" value="/srv/7d2dsrv/server/<your-server-instance>/UserDataFolder" /> <!-- Use this to override where the server stores all generated data, including RWG generated worlds. Do not forget to uncomment the entry! -->
<property name="SaveGameFolder" value="/srv/7d2dsrv/server/<your-server-instance>/SaveGameFolder" /> <!-- Use this to only override the save game path. Do not forget to uncomment the entry! -->
```

Telnet needs to be enabled so the script can send commands to the server. Don't set a password for it, just make sure the firewall blocks the default telnet port 8081. The script will still be able to access the telnet session because it's ruinning on the same machine.

```xml
<property name="TelnetEnabled" value="true"/> <!-- Enable/Disable the telnet -->
<property name="TelnetPort" value="8081"/> <!-- Port of the telnet server -->
<property name="TelnetPassword" value=""/> <!-- Password to gain entry to telnet interface. If no password is set the server will only listen on the local loop back interface -->
```

-------------------------
