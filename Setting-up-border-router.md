# Border Router

Prerequisite:
- [Setting up border router](https://github.com/KRVPerera/sense/wiki/Running-our-Hello-world-in-F-I-T-IOT%E2%80%90LAB)

A border router is essential to connect to outside of the IOT Testbed. This RIOT example is already set up with a routing protocol and wireless network to connect to the nodes inside the test bed. It is connected to the outside via ethernet. More correctly ETHOS (Ehernet Over Serial)

### Public IPv6

IOT Testbed has several sites and they have their own public IPv6 ranges. [IPv6 subnetting in IOT Test Bed](https://www.iot-lab.info/legacy/tutorials/understand-ipv6-subnetting-on-the-fit-iot-lab-testbed/index.html)

### Assign the IPv6 address

According to the site, you start the border router node and choose an IPv6 address from the address range provided by the web site.
After choosing the IPv6 address from the above website, add it to the `scripts\setup_env.sh`file.

Change the [line](https://github.com/KRVPerera/sense/blob/160b42ab1d5b21e2ba4d8a635e8d0dd5b49d888c/scripts/setup_env.sh#L37) in the `setup_env.sh` file to provide IPv6 address to the border router.

```bash
export BORDER_ROUTER_IP=2001:660:4403:0497::1/64
```