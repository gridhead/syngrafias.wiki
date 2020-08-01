- Install `python3` and `pip` with your GNU/Linux distribution-specific package managers.
- Install and upgrade **virtualenv** if not already done.
```shell script
$ pip3 install virtualenv --user
```
- Clone the repository on your local storage and make it your current working directory.
```shell script
$ git clone https://github.com/t0xic0der/syngrafias.git
$ cd syngrafias
```
- Create a virtual environment.
```shell script
$ virtualenv venv
```
- Activate the virtual environment.
```shell script
$ source venv/bin/activate
```
- Install all dependencies for the project.
```shell script
(venv) $ pip3 install -r requirements.txt
```
- Run the *Syngrafias Collaborator Server* with the tweakable options shown below.
```shell script
(venv) $ python3 servdocs.py --version
Syngrafias Collaborator by AstroSonic, version 01082020
```
```shell script
(venv) $ python3 servdocs.py --help
Usage: servdocs.py [OPTIONS]

Options:
  -s, --servport TEXT  Set the port value for Collaborator [0-65536]  [required]
  -c, --sockport TEXT  Set the port value for WebSockets [0-65536]  [required]
  -6, --ipprotv6       Start the server on an IPv6 address  [required]
  -4, --ipprotv4       Start the server on an IPv4 address  [required]
  --version            Show the version and exit.
  --help               Show this message and exit.
```
```shell script
(venv) $ python3 servdocs.py -s 6969 -c 9696 -4
```
- Open another terminal in the same directory of the cloned repository and activate the virtual environment there too.
```shell script
$ source venv/bin/activate
```
- As requirements were already met in the previous steps for this virtual environment, simply run the *Syngrafias WebSockets Server* with the tweakable options shown below.
```shell script
(venv) $ python3 webesock.py --version
Syngrafias WebSockets by t0xic0der, version 22072020
```
```shell script
(venv) $ python3 webesock.py --help
Usage: webesock.py [OPTIONS]

Options:
  -c, --chatport TEXT  Set the port value for WebSockets [0-65536]  [required]
  -6, --ipprotv6       Start the server on an IPv6 address  [required]
  -4, --ipprotv4       Start the server on an IPv4 address  [required]
  --version            Show the version and exit.
  --help               Show this message and exit.
```
```shell script
(venv) $ python3 webesock.py -c 9696 -4
```
- Keep in mind that the IP version must be the same for both the collaborator and websockets servers. For instance - If you want your service to function on IPv6 - provide `-6` suffix to both of the servers.
- Also note that the arguments for the service (that is after `-s` suffix and `-c` suffix) must be different as the port numbers that you provide for collaborator and websocket servers would otherwise conflict.
- The argument for the websockets server (the one after `-c` suffix) should be the same as that argument for the collaborator server (the one after `-c` suffix).
- Make a note of your device's IP address - keeping in mind the IP version you chose while initiating the servers and ensure if your device is reachable in your network.
- To access the collaborator webinterface,
    - Devices in your network can simply head over to ```http://<YOUR-LOCAL-IP-ADDRESS>:6969/olive/``` on a web browser.
    - To ensure that the server is discoverable across the internet, enable port forwarding or use the IPv6 mode.
    - Simply replace the port number provided here with the one that you provided while initiating the collaborator server - Specifically the one after the `-s` suffix.
    - The IPv6 mode is natively supported though it is really upto your internet service provider if IPv6 addresses are made available to you or not.
- Playing around with the webinterface, you can
    - Enter the webinterface by typing in your alias and generating a workspace identity.
    - Keep a copy of the identity as that is how your fellow collaborators can join this workspace.
    - Let your friend join the workspace by entering in their alias and your workspace identity.
    - Begin with exploring intuitive cells
        - Create cells by clicking on the **`PLUS`** button. The created cells are created for everyone sharing your workspace.
        - Discard cells by clicking on the **`CROSS`** button. The discarded cells are removed for everyone sharing your workspace.
        - Rearrange the cells by using mouse **`DRAG-N-DROP`** operation. Rearrangement of cells is not conveyed to everyone.
    - Move on to editing contents
        - Rename document title collaboratively. The modified document title is conveyed to everyone sharing your workspace.
        - Rename cells separately collaboratively. The modified cell names are conveyed to respective cells for everyone sharing your workspace.
        - Edit cell contents collaboratively. The modified cell contents are conveyed to respective cells for everyone sharing your workspace.
    - Retain and retrieve your work
        - Retain the progress by clicking on the **`SAVE CURRENT`** button on the sidebar. This will save a copy of the document locally.
        - Retrieve the document and continue working by clicking on **`OPEN DOCUMENT`** button on the sidebar with a local upload.
        - Keep a check on activities done by clicking on the **`LINE-GRAPH`** button. You would see all activities done by every collaborator.
    - Dive into other features
        - Access the in-app documentation by clicking on the **`VIEW INSTRUCTIONS`** button on the sidebar.
        - Know more about the web application by clicking on the **`ABOUT SYNGRAFIAS`** button on the sidebar.
        - Tweak the webinterface's look and feel by clicking on the **`PERSONALIZE THEMES`** button on the sidebar.
        - End your session by clicking on the **`RESTART SESSION`** button on the sidebar.
- Once you are done with the servers, head back to the terminals and press ```[Ctrl+C]``` to stop the servers.
- When done tinkering, deactivate the virtual environment in both the terminals.
```shell script
(venv) $ deactivate
```
- Give stars to the repository if you found it useful.