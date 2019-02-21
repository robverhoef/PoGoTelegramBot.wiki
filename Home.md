# Welcome to the PoGoTelegramBot wiki!
## Running the bot with systemd
Running your bot as a system service appears to be more solid then running it with a javascript solution like foreverjs.  
To run this bot as a system service, using systemctl on Linux, you will have to create a service file.   
It might look like this:

```[Unit]
# replace all {some_value} with your own values, WITHOUT the accolades
Description={your_application_description}
# Requires=After=mysql.service       # Requires the mysql service to run first
StartLimitBurst=5
StartLimitIntervalSec=2

[Service]
ExecStart=/usr/bin/node {absolute_path_to_your_index.js}
# Required on some systems
WorkingDirectory={absolute_path_to_your_project_directory}
Restart=always
 # Restart service after 1 second if node service crashes
 RestartSec=1
 # Output to syslog
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier={your_bot_identifier}
# we don't want this to run as root user"
User={your_unix_user}
Group={your_unix_group}
# Environment settings
Environment=NODE_ENV=production 
Environment=PORT={your_port_number}
Environment=TZ={your_timezone. I.e. 'Europe/Amsterdam'}
Environment=BOT_TOKEN={your_telegram_bot_token}
Environment=BOT_URL={your_secret_bot_url}
Environment=BOT_USERNAME={username_of_your_bot}
Environment=BOT_PATH=/
Environment=GROUP_ID={your_telegram_supergroup_ID}

[Install]
WantedBy=multi-user.target
```

Save this file in /etc/systemd/system as -for example- mybot.service.  
After editing this file you should always run 
> sudo systemctl daemon-reload

From now on you can start/stop/restart your service with:  
> sudo systemctl restart mybot.service  
