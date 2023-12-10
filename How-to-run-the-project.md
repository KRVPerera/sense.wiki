### More Details

- Sensor Layer [docs/Sensor](https://github.com/KRVPerera/sense/blob/4340af737ee8b608d5924ff08c33486e86bc59cc/docs/SENSOR.md)
- Networking Layer [docs/Network](https://github.com/KRVPerera/sense/blob/4340af737ee8b608d5924ff08c33486e86bc59cc/docs/NETWORK.md)
- Server side (Data Layer) [docs/Server](https://github.com/KRVPerera/sense/blob/4340af737ee8b608d5924ff08c33486e86bc59cc/docs/SERVER.md)


### Prerequisite to understand clearly:
- [Running our Hello world in F I T IOT‐LAB](https://github.com/KRVPerera/sense/wiki/Running-our-Hello-world-in-F-I-T-IOT%E2%80%90LAB)
- [Setting up border router](https://github.com/KRVPerera/sense/wiki/Setting-up-border-router)

### How to run:
If you already tried our [How to Run Hello | Sense Wiki](https://github.com/KRVPerera/sense/wiki/Running-our-Hello-world-in-F-I-T-IOT%E2%80%90LAB) example you can skip 1-5
1. Clone the repo ideally to the home folder in an SSH from end of the IOT test bed
2. If this is your first time, you have to authenticate using `iotlab-auth` command
3. Run this command in the sense folder to get RIOT. `git submodule update --init`
4. Change the site here (SENSE_SITE) in [setup_env.sh#L4 | Sense](https://github.com/KRVPerera/sense/blob/main/scripts/setup_env.sh#L4). Without running the system from the same site we cannot ssh directly into nodes.
5. Border router IP. 
- We are automatically assigning this according the site name you provided in above point 4. 
- But you can do it manually as well.Change the boarder router IP here (BORDER_ROUTER_IP) in [setup_env.sh | Sense](https://github.com/KRVPerera/sense/blob/27b935a44a8a17de54a6b4f463ea0e086fbcb665/scripts/setup_env.sh#L70) according to [IPv6 | FIT IoT Testbed](https://www.iot-lab.info/docs/getting-started/ipv6/)
6. Set the CoAP server IP (amazon in our case) in the terminal using `export COAP_SERVER_IP="[2001:660:4403:497:a417:1216:7ea7:9acb]:5683"`. How to setup the server is explained in our docs [docs/Server.](https://github.com/KRVPerera/sense/blob/4340af737ee8b608d5924ff08c33486e86bc59cc/docs/SERVER.md)
7. Run the command `make run_mini_project_1` from the sense home directory.
8. If the default nodes are busy, change the initial node number here [setup_env.sh#L29 | Sense](https://github.com/KRVPerera/sense/blob/27b935a44a8a17de54a6b4f463ea0e086fbcb665/scripts/setup_env.sh#L29)


> [!TIP]
> Our demo video can be a hand one experience setup for you here [IoT mini project Group 12 | Youtube](https://youtu.be/Y-Kq7G6Sz5Q) video.
