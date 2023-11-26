### More Details

- Sensor Layer [docs/Sensor](https://github.com/KRVPerera/sense/blob/4340af737ee8b608d5924ff08c33486e86bc59cc/docs/SENSOR.md)
- Networking Layer [docs/Network](https://github.com/KRVPerera/sense/blob/4340af737ee8b608d5924ff08c33486e86bc59cc/docs/NETWORK.md)
- Server side (Data Layer) [docs/Server](https://github.com/KRVPerera/sense/blob/4340af737ee8b608d5924ff08c33486e86bc59cc/docs/SERVER.md)


### Prerequisite to understand clearly:
- [Running our Hello world in F I T IOT‐LAB](https://github.com/KRVPerera/sense/wiki/Running-our-Hello-world-in-F-I-T-IOT%E2%80%90LAB)
- [Setting up border router](https://github.com/KRVPerera/sense/wiki/Setting-up-border-router)

### How to setup and run testbed side:
1. Clone the repo ideally to the home folder in a SSH from end of the IOT test bed
2. If this is your first time you have to authenticated using `iotlab-auth` command
3. Run this command in the sense folder to get RIOT. `git submodule update --init`
4. Change the site here (SENSE_SITE) in [setup_env.sh](https://github.com/KRVPerera/sense/blob/main/scripts/setup_env.sh#L4)
5. Change the boarder router IP here (BORDER_ROUTER_IP) in [setup_env.sh](https://github.com/KRVPerera/sense/blob/4340af737ee8b608d5924ff08c33486e86bc59cc/scripts/setup_env.sh#L44) acording to [this document](https://www.iot-lab.info/legacy/tutorials/understand-ipv6-subnetting-on-the-fit-iot-lab-testbed/index.html)
6. Set the CoAP server IP (amazon in our case) in the terminal using `export COAP_SERVER_IP="[2001:660:4403:497:a417:1216:7ea7:9acb]:5683"`
7. Run the command `make run_mini_project_1` from the sense home directory.
8. If the default nodes are busy, change the initial node number here [setup_env.sh#L6](https://github.com/KRVPerera/sense/blob/160b42ab1d5b21e2ba4d8a635e8d0dd5b49d888c/scripts/setup_env.sh#L6C1-L6C45)

> [!TIP]
> Detailed explanation can be found in this [demo](https://youtu.be/Y-Kq7G6Sz5Q) video.

### How to setup the server:

 Please refer to our detailed guide on server [docs/Server.](https://github.com/KRVPerera/sense/blob/4340af737ee8b608d5924ff08c33486e86bc59cc/docs/SERVER.md)
