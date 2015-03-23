1. Clone this repository and navigate into the clone's directory.
2. Run the command `sudo ./setup/server_provision.sh` to install all dependencies and setup cahoots.
3. Run the command `nohup ./web/server.py $` to start the web interface/api.
4 To terminate the server: Run the command `killall server.py`
5. Note: You can change the port the server runs on in /web/config.py. Some ports (ex: 80) require a privileged user.