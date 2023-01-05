## How to enable X11 forwarding to display HazelcastDesktop and PadoDesktop?

First, install X11 on your local machine if you haven't done so.

- macOS: [XQuartz](https://www.xquartz.org/)
- Windows: [Xming](http://www.straightrunning.com/XmingNotes/)

```bash
# ssh into your remote machine
ssh -i private.key opc@150.136.138.255

# install xauth
sudo yum install xorg-x11-xauth
```

To enable X11 forwarding, specify the `-X` option as follows.

```bash
# From your local machine, ssh into the remote machine
ssh -i private.key -X opc@150.136.138.255

# From the remote machine, run any GUI apps
create_app -product hazelcast -app desktop
cd_app desktop/bin_sh
./desktop
```

You should see the desktop display on your screen.
