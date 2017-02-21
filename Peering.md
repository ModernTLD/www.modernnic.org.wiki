**Peering** (in computer networking terminology) is the voluntary interconnection of two or more network resources for the purpose of exchanging traffic between the users of each network. For our purposes in the alt-root scene, we define peering as the agreed mutual resolution of top-level domains across 2 or more alternative DNS roots.

## Peering with ModernNIC

There's 3 primary routes to having your TLD peered with ModernNIC resources:

### Option 1: Joining ModernNIC

This is the option we'd likely recommend to new or relatively inexperienced TLD operators. Joining ModernNIC entails your organization going through a [[TLD Application]] process to join the ModernNIC board. ModernNIC does not operate like traditional alt-roots, where all TLDs are controlled by a single central entity: we encourage TLD operators to provide their own policies, structure, and administration. TLD operators operate in a mostly independent setting, with few (but, to be clear, not zero) [[policies]] from ModernNIC directly.

Your organization would exist as a subset of ModernNIC, and we would be able to take over operations on a technical level if you ever have to close operations, offering long-term support to your userbase you may acquire. This is especially ideal for new operators as it might place a bit more trust behind them if their network can prove to be reliable.

The constraints and limitations of ModernNIC [[policies]] and the application process might not be ideal for specific use-cases though, in which case there are other options. A good example of **Option 1** would be [[ModernTLD]].

### Option 2: Joining the Global Alt-Root Federation

*see [[Global Alt-Root Federation]] for more details.*

The Global Alt-Root Federation is a new concept currently in development by [[ModernNIC]] to facilitate and promote the peering between alternative DNS roots. This method would involve you creating your own alt-root directly, and being able to maintain the infrastructural maintenance that comes with it.

It is likely that the federation would only accept alt-roots with some trust and at least 1 year of operational experience, so this likely isn't the way to go for anybody new to the TLD scene. Additionally, currently (2017-02-20) the only member of this federation is [[ModernNIC]], but we are actively seeking out other alt-roots to join. All roots participating would be required to mutually peer all zones with each other.

### Option 3: Manually Establishing Peering Agreements

If you operate an alternative DNS root that may be denied by the Global Alt-Root Federation, or for whatever reason you cannot join, you can always attempt to establish a peering agreement with ModernTLD by proposing it on our [[mailing list]] for further discussion. Peers established and approved this way are not guaranteed to be peered across the entire network (for example, if ModernNIC peers with [[OpenNIC]], and you establish peering with ModernNIC, you would not necessarily be a part of the OpenNIC network). For that to take effect you would also need to manually establish an agreement with OpenNIC (or any other alt-root) as well. For this reason we recommend one of the above 2 options as the route to follow, as it creates a more uniform scene in the alt-root community.