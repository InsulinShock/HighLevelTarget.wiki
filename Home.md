Welcome to the HighLevelTarget wiki!

# Setup Instructions
## Windows
1. Install [Windows Developer preview for WSL 2](https://docs.microsoft.com/en-us/windows/wsl/wsl2-install)
2. Install [Docker Desktop WSL 2 backend](https://docs.docker.com/docker-for-windows/wsl-tech-preview/)
3. In Windows Store, install the Ubuntu from Windows store.
4. Launch the Ubuntu-18.04 LTS app.
5. Select **username** and **password**. Close the Ubuntu app by entering `exit`. In Windows, kill the app `wsl -t Ubuntu-18.04`.
6. In Windows command line, set `wsl --set-version Ubuntu 2` to make the Ubuntu container use WSL2.
7. In Windows, open Docker settings. Check **Enable the experimental WSL 2 based engine** and **Expose daemon on tcp://localhost:2375 without TLS**. Click **Apply & Restart**.
8. In Windows, open Docker settings. In resources, enable the **Ubuntu-18.04** container. Click **Apply & Restart**.
8. Launch the Ubuntu-18.04 app.
9. Run `sudo .\scripts\install_docker.sh`. Close the Ubuntu app by entering `exit`. In Windows, kill the app `wsl -t Ubuntu-18.04`.
10. Run the Ubuntu-18.04 app.
11. Run `sudo .\scripts\configure_wsl_to_connect_to_docker.sh`.
12. Run `sudo .\scripts\set_user_permissions.sh`.
13. Validate configuration `docker info`. This will show a detailed report on the connection to the docker daemon.
14. Fails on closing then opening the Ubuntu app again... something is being overwritten on start.


 