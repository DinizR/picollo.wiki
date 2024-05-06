# How to Install Picollo

To install Picollo and run it in a considered environment, you should follow the steps:

1. Download a release of **picollo-node.zip** from github here: [Picollo Releases](https://github.com/DinizR/picollo/releases).
2. Extract the zip file in the folder you want to run it, advice the installation on /opt/picollo-node when using linux or \Program Files\Picollo-Node for Windows.
3. Download a Java Runtime to execute the application here: [JRE 11](https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/downloads-list.html)(it is recommended JRE version 11).
4. Install the JRE.


If you are installing on linux follow the steps:
1. Create a systemd unit file for your service. Create this file in the /etc/systemd/system/ directory. Let's name it picollo.service with the following code (**remember replace the User entry by a service user name**):
```plaintext
[Unit]
Description=Picollo Service
After=network.target

[Service]
User=your_username
WorkingDirectory=/opt/picollo-node
ExecStart=/opt/picollo-node/bin/start.sh
ExecStop=/opt/picollo-node/bin/stop.sh
SuccessExitStatus=143
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```
2. Reload systemd: 
```plaintext
sudo systemctl daemon-reload
```
3. Start the service:
```plaintext
sudo systemctl start picollo
```
4. Enable the service to start automatically:
```plaintext
sudo systemctl enable picollo
```
5. Check the status:
```plaintext
sudo systemctl status picollo`
```

If you are installing on Windows follow the steps: 

1. Go to the **\Program Files\Picollo-Node\bin** directory
2. Execute the following command to install Picollo as a service:
```plaintext
picollo.exe install
```
3. To make an automatic restart service open the Services management console:
```plaintext
Press Win + R to open the Run dialog.
Type services.msc and press Enter.
```
4. Find your service in the list of services, "**Picollo Node Service**".
5. Right-click on your service and select Properties.
6. In the Properties window, go to the "**General**" tab.
7. In the "**Startup type**" dropdown menu, select "**Automatic**".
8. Click **Apply** and then **OK** to save the changes.
