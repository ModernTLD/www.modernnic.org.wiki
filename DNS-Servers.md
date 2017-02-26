This is a list of all our current **DNS Servers**. These servers provide access to and authority over the [[ModernNIC]] network. [Tier 2](#Tier 2) servers are the servers that should be used when [configuring your devices](Getting Started), *not* [Tier 1](#Tier 1) or [Tier 0](#Tier 0) servers. More details below.

## Tier 2

**Tier 2** servers are recursive open resolvers. They provide access to the ModernNIC network from clients. **These should be used when [setting up with ModernNIC](Getting Started).** We try to somewhat limit the amount of servers on this list for reliability purposes, but you can always [set up your own Tier 2](Creating a Tier 2 Server) server, public or private, if you're so inclined. If you want your server added to this list, please contact us on [[IRC]] or the [[Mailing List]]

| Hostname | IP Address(es) | Operator | Location | Sponsor |
| -------- | -------------- | -------- | -------- | ------- |
| ns1.us.t2.modern.nic | 138.197.25.214<br>2604:a880:800:10::1f02:d001 | Jonah Aragon | New York, NY, US | [[ModernTLD]] |
| ns2.us.t2.modern.nic | 13.65.149.11 | Jonah Aragon | San Antonio, TX, US | [[ModernTLD]] |
| ns3.us.t2.modern.nic | 52.173.73.208 | Jonah Aragon | Iowa, US | [[ModernTLD]] |

## Tier 1

**Tier 1** servers are the authority servers for each [TLD](ModernNIC Namespaces) [we](ModernNIC) provide. These servers are not recursive and should never be used when [setting up](Getting Started) your devices. These are important to use when [setting up your own Tier 2](Creating a Tier 2 Server) or [peering with ModernNIC](Peering).

| Hostname | IP Address(es) | Operator | Location | TLDs |
| -------- | -------------- | -------- | -------- | ---- |
| ns1.t1.modern.nic | 13.66.220.236 | [[ModernTLD]] | Washington, USA | `.o`, `.modern.nic` |
| ns2.t1.modern.nic | 52.175.202.64 | [[ModernTLD]] | Washington, USA | `.o`, `.modern.nic` |

## Tier 0

**Tier 0** (Zero) servers are the official root authorities for [[ModernNIC]]. They should be utilized as the official master servers for the [[root zone]]. They also in general slave all ModernNIC [TLDs](ModernNIC Namespaces), acting as super-Tier-1s. These servers are not recursive and should never be used when [setting up](Getting Started) your devices.

| Hostname | IP Address(es) | Operator | Location | Status |
| -------- | -------------- | -------- | -------- | ------ |
| ns1.t0.modern.nic | 45.55.112.199<br>2604:a880:1:20::21fc:e001 | [[ModernTLD]] | San Francisco, CA, USA | Live |
| ns2.t0.modern.nic | 191.237.46.141 | [[ModernTLD]] | Virginia, USA | Live |