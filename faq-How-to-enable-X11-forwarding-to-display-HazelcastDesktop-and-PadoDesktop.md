## How to enable X11 forwarding to display HazelcastDesktop and PadoDesktop?

First, install X11 on your local machine if you haven't done so. For example, for macOS, [XQuartz](https://www.xquartz.org/) seems to be popular.

```bash
# ssh into your remote machine
ssh -i private.key opc@150.136.138.255

# install xauth
sudo yum install xorg-x11-xauth
```

To enable X11 forwarding, specify the `-X` opotion as follows.

```bash
# From your local machine:
ssh -i private.key -X opc@150.136.138.255

# From remote machine:
create_app -product hazelcast -app desktop
cd_app desktop/bin_sh
./desktop
```

You should see the desktop display on your screen.
