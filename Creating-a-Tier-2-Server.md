A **Tier 2** server is used for looking up records in the domain name system. Alternative names include "open resolvers" or "recursive servers."

#### Recommended Minimum Specifications

* Linux: Single CPU, 512 MB RAM, 4GB HDD

#### Considerations

If you are considering setting up a **[public Tier 2 server](DNS Servers)**, please keep the following points in mind. These are less applicable if you are simply running a server for your own personal usage.

* Your server and network equipment, including your internet connection, must be reliable.
* Typical bandwidth usage may only be a few-hundred MB/month, but a DDoS attack can easily put you into hundreds of gigabytes in a few days!
* You will personally need to monitor your equipment and be willing to quickly resolve any failures. This includes having the knowledge to troubleshoot both hardware and software failures. We rely on server reliability for a stable network.
* When your service becomes unavailable from the internet for more than two hours, you will receive an automated email warning. Please do not ignore these emails -- you will only receive them when there is a problem.
* Tier-2 servers will experience DDoS attacks. Check out [this page on the OpenNIC wiki](http://wiki.opennicproject.org/Tier2Security) for useful information on how to mitigate these attacks. Other community members and operators can do what they can to provide assistance, however ultimately it is your responsibility to ensure that your own servers do not participate in man-in-the-middle or amplification attacks. You do not want to become part of an attack!
* Various attacks will use up a lot of bandwidth. If your provider places data caps on your monthly internet usage, you may want to reconsider having a public service. Every attack is different, so no predictions can be on what your data usage will be each month -- however as an example, attacks can continue for several months and have been known to blast up to 20Mb/s of queries to an individual server. If you wish to run a public service, be prepared for the worst!
* Alternatively to offering DNS services from your home, which likely has slower response times and lower bandwidth caps, consider offering a Tier 2 from a VPS provider like [DigitalOcean](https://m.do.co/c/fb6730f5bb99), Vultr, Linode, etc. **[Click here for $10 free credit](https://m.do.co/c/fb6730f5bb99) (2 months) for your own server on DigitalOcean.* Using that link is greatly appreciated because it also serves to support [[ModernNIC]]'s infrastructure through affiliate credits!

## Configuration Options

We currently officially support two configuration options for Tier 2 servers, both using BIND9:

* [BIND9 Slaved Zones Method](#bind-slaved-zones)
  * **Required** if you are planning on running a [public Tier 2 server](DNS Servers) (planning to add your server to the official servers list)
* [BIND9 Root Hints Method](#bind-root-hints)
  * Useful if you need a quick and simple configuration in a private network. We generally recommend the root hints method for most configurations, however.

### BIND Slaved Zones

**Tip!:** If you're creating a Tier 2 server on [DigitalOcean](https://m.do.co/c/fb6730f5bb99), click [here](DigitalOcean) if you'd like to use an automated script to set up your server (using DigitalOcean's user-data).

Benefits:
* Local redundancy of zone files.
* Minimize the number of queries sent to other servers.
* No reliance on other ModernNIC servers for resolving ModernNIC domains.

Downsides:
* Requires manual updates when new TLDs or peers are added to the ModernNIC root.

**First**: install BIND: `apt-get update && apt-get install -y bind9`

#### Quick Copy/Paste Commands

If you need to set your server up as quickly as possible, you can just paste the following block right into an SSH client, etc., and you'll be on your way. This assumes BIND was installed to `/etc/bind`, and the BIND directory is set to `/var/cache/bind`. These are the defaults on Ubuntu 16.04. (If you know your OS has different defaults, or you've changed the BIND configuration, skip to the next section for detailed installation).

These commands should be run as `root`.

```
wget -O /etc/bind/named.conf.modernnic http://138.197.44.179/named.conf.modernnic
sed -i -e "s/dnssec-validation auto;/dnssec-validation auto; recursion yes; allow-query { any; };/" /etc/bind/named.conf.options
echo "include \"/etc/bind/named.conf.modernnic\";" >> /etc/bind/named.conf
sed -i -e 1,6d /etc/bind/named.conf.default-zones
systemctl restart bind9
```

#### Manual Configuration

*We can't account for every possible installation, this is basically in-depth instructions on how we configured our servers (using Ubuntu 16.04 primarily). You may have to change some parts (file locations especially) for different operating systems, etc. If you have any questions feel free to contact us on [[IRC]] or our [[Mailing List]]!*

After installing BIND, create the file `/etc/bind/named.conf.modernnic` with the following content:

```
zone "." IN{
   type slave;
   file "/var/cache/bind/root.zone";
   masters { 45.55.112.199; 191.237.46.141; };
};
zone "modern.nic" IN{
   type slave;
   file "/var/cache/bind/modern.nic.zone";
   masters { 13.66.220.236; 52.175.202.64; };
};
zone "o" IN{
   type slave;
   file "/var/cache/bind/o.zone";
   masters { 13.66.220.236; 52.175.202.64; };
};
```

Next, open `/etc/bind/named.conf.options` and add the following lines within the `options` block:

```
recursion yes; 
allow-query { any; };
```

This allows users to query your server for DNS information. Now open `/etc/bind/named.conf` and add the following line to the bottom of the file:

```
include "/etc/bind/named.conf.modernnic";
```

Finally, remove these first 6 lines from `/etc/named.conf.default-zones`:

```
// prime the server with knowledge of the root servers
zone "." {
	type hint;
	file "/etc/bind/db.root";
};

```

Now restart `bind9` (`systemctl restart bind9`) and resolution should be fully functional!

### BIND Root Hints

Benefits:
* Very easy configuration
* No manual updates required when new TLDs/peers are added to ModernNIC.

Downsides:
* Higher reliance on other ModernNIC servers (Tier 1 and Tier 0 servers, specifically).
* No redundancy in the event of T1/T0 outages.

1. Install `bind9` with your favorite package manager, it's available by default from the vast majority of operating systems.
2. Most operating systems will install `bind9` to either `/etc/bind` or `/var/named`. In one of those directories, open `named.conf` with your favorite text editor. You should see a block similar to this: