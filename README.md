# Network Device Inventory

Network Device Inventory is a Windows service that Scans your network's Subnets on a schedule and keeps a permanent inventory of every Device on them, together with the full History of how each one changes. You use it in a web browser: the service serves its own UI over HTTPS, so there's nothing to install on anyone's PC.

A one-off network scan gives you a snapshot with no memory. This keeps the memory. It knows which Devices someone has already identified, tells you when something new turns up, a Device you've identified changes address, or a Device you care about goes Missing, and records every Change with who or what made it.

## What it does

- **Scans on a schedule.** Every Subnet in the Scan list is Scanned every 15 minutes by default. An Admin can change the Scan interval, start a Scan at any time, or Pause the inventory so it doesn't touch the network on its own. Pages update live while Scans run.
- **Keeps identity predictable.** Each MAC address starts as its own Device. Devices that turn out to be the same thing, such as a laptop's Wi-Fi and Ethernet, are combined only when an Operator Merges them, and a mistaken Merge can be undone with Detach. The system flags Possible duplicates but never merges on its own.
- **Tracks recognition.** Every Device starts Unrecognised until an Operator acknowledges it, so the Unrecognised list always answers "what has nobody identified yet?" An Acknowledged Device becomes Unrecognised again if it's guessed to be a different Device type, and IP changed if it turns up at a different IP address, or gains or loses one, until an Operator acknowledges the IP change. A router or layer 3 switch with one MAC on several Subnets is one Device with an address on each. Operators record each Device's Device ID, Manufacturer, Model, System, Location and Notes.
- **Works out what Devices are, gently.** Fingerprints (open ports, service banners and a guessed Device type) are gathered separately from Scans and need no credentials. Protected Devices and every Device in a Protected range never have their ports probed, so fragile equipment such as PLCs and building systems is left alone.
- **Is honest about uncertainty.** If a Subnet can't be checked properly, for example because its Router didn't answer, that Scan is Inconclusive for the Subnet and its Devices keep their previous Status. Nothing is wrongly marked Missing.
- **Sends Notifications that matter.** Mark a Device as Watched to hear when it goes Missing and when it returns. Notifications go by email or to Teams, Slack or any other webhook, and each Destination receives only the kinds an Admin chooses for it. New Unrecognised Devices, Acknowledged Devices whose IP address changes, Subnets that stay Inconclusive and an HTTPS certificate that's about to expire are notified too.
- **Keeps History forever.** Every Change to a Device is recorded with when it happened and who made it: a named person or the system. History is kept when a Device is Retired, Merged or goes Out of scope, and an Audit log records what Admins change.
- **Has Roles for your colleagues.** Viewers can see everything and export lists to CSV. Operators do the day-to-day work on Devices. Admins also control what's scanned, Router credentials, Notifications, the certificate, Backups, settings and Accounts.

## How it runs

- **As a Windows service** called `NetDeviceInventory`, under its own least-privilege virtual account. It starts with Windows and needs no one signed in.
- **With one database file.** Everything is stored in a single SQLite file in `%ProgramData%\NetDeviceInventory`, kept apart from the program so that upgrades replace the program and keep the data. Backups are made nightly and kept beside it, until an Admin chooses another folder.
- **In your browser over HTTPS.** The service listens on port 443, or 8443 if 443 is already taken, and an Admin can choose another port. The installer adds a Windows Firewall rule so other PCs can reach it. Open `https://<server-name>/`, or use "Network Device Inventory" in the server's Start menu.
- **With its own certificate to start with.** The service makes a self-signed HTTPS certificate, so browsers warn that the connection isn't private until an Admin replaces it on the Certificate page.
- **With its own Accounts.** Accounts live in the inventory itself, with no directory service. The first Admin Account is created on a setup page that works only in a browser on the server itself.
- **With its own scanner.** Discovery uses ping, TCP connect probes and ARP built into the program. It doesn't use Nmap or the Npcap capture driver. On Subnets reached through a router, it learns MAC addresses by reading the Router's ARP table over SNMP v2c or v3.

## Requirements

- **64-bit Windows Server 2016 or later, or Windows 10 or 11**, on a machine that stays on.
- **Windows administrator rights** to install, upgrade and uninstall.
- **Nothing to install first.** The .NET runtime is included in the release.
- **Network reach** from the server to every Subnet you want to Scan. For Subnets behind a router, the router needs SNMP v2c or v3 read access to its ARP table. Without it, Devices there are identified by IP address only.
- **A modern web browser** on any PC that can reach the server.

## Try it first: the Demo inventory

The release includes a Demo inventory: the same program running with a made-up network and two weeks of example History, so you can try every page before it goes anywhere near your own network. Nothing is installed, nothing on your network is Scanned or probed, and no Notifications are sent.

1. Download `NetDeviceInventory-<version>.zip` from the [latest release](https://github.com/ericmcfall/NetDeviceInventory/releases/latest), then unblock and extract it, as in steps 1 and 2 of [Install](#install). Any 64-bit Windows 10 or 11 PC will do.
2. In the extracted folder, double-click **Try the demo**. It doesn't need administrator rights.
3. After a few seconds your browser opens `https://localhost:5237/`. It warns that the connection isn't private every time the Demo starts, because the Demo makes a new certificate each time: choose **Advanced**, then **Continue** (or **Proceed**).
4. Sign in as `admin`, `operator` or `viewer` to see what each Role can do. They all have the password `demo-password`, and the Sign in page lists them.
5. Close the **Try the demo** window to end it.

What the Demo inventory does:

- **Shows a made-up organisation.** About 45 Devices on four Subnets in `10.20.0.0/16`: an Office found by ARP, Building services and Wi-Fi read from a Router's ARP table, and an IP-only Workshop. Every name and address is invented, and every email and web address is at `example.com`, but MACs start with real manufacturers' prefixes, so NIC vendors and Device types are worked out by the real rules.
- **Has two weeks of History.** It's built by the real program, so it shows every state the user guide talks about: Unrecognised, Acknowledged and IP changed Devices with their details, Missing and Retired ones, Watched and Protected ones, a core switch with an address on several Subnets, a Merge, a Possible duplicate to sort out, an Inconclusive Scan and two Destinations for Notifications.
- **Shows a little life.** Each Scan moves the made-up network on a step: a phone leaves, a Watched camera goes Missing and comes back, and a new Device turns up. **Scan now** on the Devices list shows the next step straight away.
- **Sends nothing.** Notifications are recorded instead. As `admin`, the Notifications page shows exactly what each Destination would have received, under **Would have been sent**, and **Send test** adds one there.
- **Stays on your PC.** It listens on `localhost` only, so nothing else on your network can reach it, and it keeps its database in a folder of its own, `%ProgramData%\NetDeviceInventory Demo`. A banner on every page says it's a Demo.
- **Starts afresh every time.** Everything you did in it is wiped the next time it starts.
- **Never runs as the installed service.** The Demo is turned on by the `Inventory:Demo` setting, which **Try the demo** passes on the command line. If it were ever set in the installed service's settings, the service would refuse to start and say why in the Application event log, rather than quietly becoming a Demo.

## Install

1. Download `NetDeviceInventory-<version>.zip` from the [latest release](https://github.com/ericmcfall/NetDeviceInventory/releases/latest) and copy it to the server.
2. Right-click the zip, choose **Properties**, tick **Unblock** if it's there and click **OK**. Then right-click it again and choose **Extract All**.
3. In the extracted folder, double-click **Install**, and click **Yes** when Windows asks for permission.
4. Wait for "Done", then press a key. Your browser opens the inventory.
5. The browser warns that the connection isn't private. That's expected, because the server made its own certificate: choose **Advanced**, then **Continue** (or **Proceed**).
6. Create the first Admin Account. Then add your Subnets, and any Routers, and the first Scan runs.

`Read me.txt` in the release has the same steps.

## Upgrade, uninstall and recovery

- **Upgrade:** extract the new release and double-click its **Install**. Devices, their History, settings and Accounts are kept. The database is backed up first, and if the new version doesn't start properly, the old one is put back automatically, exactly as it was, and you're told why.
- **Uninstall:** use **Settings > Apps > Installed apps > Network Device Inventory > Uninstall**, or double-click **Uninstall** in the release folder. Your data is kept unless you choose to delete it too, so you can install again later and carry on.
- **Install log:** if something goes wrong, the install log is at `C:\ProgramData\NetDeviceInventory\install-log.txt`.
- **Locked out of an Admin Account:** on the server, in a command prompt opened with **Run as administrator**, run:

  ```powershell
  & "C:\Program Files\NetDeviceInventory\NetDeviceInventory.Service.exe" reset-password <admin username>
  ```

- **Restoring a Backup:** stop the service, restore the Backup, then start the service again. The database it replaces is kept beside it. If the Backup came from another machine, the inventory flags the Router credentials, webhook URLs and SMTP password that need to be entered again.

  ```powershell
  Stop-Service NetDeviceInventory
  & "C:\Program Files\NetDeviceInventory\NetDeviceInventory.Service.exe" restore <backup file>
  Start-Service NetDeviceInventory
  ```

## The user guide

[The user guide](https://ericmcfall.github.io/NetDeviceInventory/) explains how to use every part of the inventory, for Viewers, Operators and Admins, and defines every term it uses, such as Device, Subnet, Scan, Missing, Inconclusive, Watched and Protected. It's one web page, and you'll find it in three places: online at <https://ericmcfall.github.io/NetDeviceInventory/>, in the release as `User guide.html`, and in the installed inventory at `https://<server-name>/guide` (Help in the sidebar opens it).

## Questions, problems and ideas

- **Questions**, and ideas you'd like to talk over: [Discussions](https://github.com/ericmcfall/NetDeviceInventory/discussions).
- **Something that doesn't work**, or an improvement you'd like: [Issues](https://github.com/ericmcfall/NetDeviceInventory/issues). The form asks for what's needed.
- **A security problem:** don't post it publicly. [SECURITY.md](SECURITY.md) says how to report it privately.

Everything in Discussions and Issues is public, so leave out your network's addresses, names and credentials. If you can show the problem in the Demo inventory, nothing about your network needs sharing at all.

## Licence

You may use Network Device Inventory free of charge and pass on the unchanged release zip. See [LICENSE](LICENSE) for the terms. The source code isn't public.
