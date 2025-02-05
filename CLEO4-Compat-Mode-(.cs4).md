CLEO5 introduced multiple script error checks and validation mechanisms. It prevents faulty scripts from crashing the game and in many cases provides the only way for script developers to notice non critical bugs.
However these features were not available in previous CLEO versions, so some scripts created with them may contain hidden mistakes. To keep such scripts working, without showing error messages, legacy compatibility modes were introduced.

# How to activate
CLEO4 compatibility mode can be enabled by renaming script's filename extension from **.cs** to **.cs4**. 
To enable legacy mode for **main.scm** modify property **MainScmLegacyMode** in configuration file **cleo\\.cleo_config.ini**.
All scripts spawned from script in legacy mode will inherit same mode.

# Changes in CLEO4 mode
Using CLEO4 or older mode for script will disable multiple warning messages about non critical problems to be displayed on screen and logged into file.