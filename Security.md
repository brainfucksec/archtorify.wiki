# Please read this section carefully before starting archtorify

**archtorify is produced independently from the Tor anonimity software and carries no guarantee from the Tor Project about quality, suitability or anything else.
Please read these documents to know how to use the Tor network safely:**

[Tor Project FAQ](https://support.torproject.org/faq/)

[Whonix Do Not recommendations](https://www.whonix.org/wiki/DoNot)

**archtorify is a bash script to start a transparent proxy through Tor to be used for a safe navigation during communications, searches or other activities with Arch Linux, but does not guarantee 100% anonymity.**

About Transparent Torification, please read [Transparent Proxy Leaks](https://gitlab.torproject.org/legacy/trac/-/wikis/doc/TransparentProxyLeaks) (mostly Microsoft Windows related) and/or consider an [Isolating Proxy](https://gitlab.torproject.org/legacy/trac/-/wikis/doc/TorifyHOWTO/IsolatingProxy)) as alternative.
See [Whonix](https://www.whonix.org/) for a complete, ready-made VM based solution (alternatively using multiple physical computers) built around the Isolating Proxy and Transparent Proxy [Anonymizing Middlebox design](https://gitlab.torproject.org/legacy/trac/-/wikis/doc/TransparentProxy#anonymizing-middlebox).

See: [Transparent Proxy: Brief Notes](https://gitlab.torproject.org/legacy/trac/-/wikis/doc/TransparentProxy#brief-notes)

## Hostname and MAC Address security risks

Applications can still learn your computer's hostname, MAC address, serial number, timezone, etc. and those with root privileges can disable the firewall entirely. In other words, transparent torification with iptables protects against accidental connections and DNS leaks by misconfigured software, it is not sufficient to protect against malware or software with serious security vulnerabilities.

See: [ArchWiki: Tor - Transparent Torification](https://wiki.archlinux.org/title/Tor#Transparent_Torification)

**Before run archtorify, you should change at least the hostname and the MAC address:**

[Setting the Hostname on Arch Linux](https://wiki.archlinux.org/index.php/Network_configuration#Set_the_hostname)

[Changing MAC Address on Arch Linux](https://wiki.archlinux.org/index.php/MAC_address_spoofing)

## Transparent Proxy with archtorify and Tor Browser

**Don't start Tor Browser when transparent browsing (archtorify) is active, this to** [avoid Tor over Tor Scenarios](https://www.whonix.org/wiki/DoNot#Allow_Tor_over_Tor_Scenarios).

## Check your Network settings

**Arch Linux is a user-centric distribution, for this, configuration of transparent proxy strongly depends on your network settings**.

Before starting the program make sure you have read the Arch Linux wiki pages [about Tor](https://wiki.archlinux.org/index.php/Tor) and [network configuration](https://wiki.archlinux.org/index.php/Network_configuration)

## Checking for leaks

After starting archtorify you can use [tcpdump](https://www.tcpdump.org/) to check if there are any internet activity other the Tor:

First, get your network interface:
```term
ip -o addr
```

or

```term
tcpdump -D
```

We'll assume its `enp0s3`.

Next you need to identify the Tor guard IP, you can use `ss`, `netstat` or `GETINFO entry-guards` through the tor controller to identify the guard IP.

Example with `ss`:
```term
ss -ntp | grep "$(cat /var/run/tor/tor.pid)"
```

With the interface and guard IP at hand, we can now use `tcpdump` to check for possible non-tor leaks. Replace IP.TO.TOR.GUARD with the IP you got from the `ss` output.
```term
tcpdump -n -f -p -i enp0s3 not arp and not host IP.TO.TOR.GUARD
```

You are not supposed to see any output other than the first two header lines. You can remove `and not host IP` to see how it would look like otherwise.

See: [Transparent Proxy: Checking for leaks](https://gitlab.torproject.org/legacy/trac/-/wikis/doc/TransparentProxy#checking-for-leaks)
