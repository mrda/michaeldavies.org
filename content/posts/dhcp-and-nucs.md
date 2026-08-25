+++
date = '2015-07-22T14:56:28+09:30'
draft = false
title = 'Dhcp and Nucs'
+++

I've put together a little test network at home for doing some [Ironic](https://github.com/openstack/ironic) testing on hardware using [NUCs](http://www.intel.com/content/www/us/en/nuc/nuc-kit-dc53427hye.html).  So far it's going quite well, although one problem that had me stumped for a while was getting the NUC to behave itself when obtaining an IP address with DHCP.

Each time I booted the network, a different IP address from the pool was being allocated (i.e. the next one in the DHCP address pool).

There's already a [documented problem](https://bugs.launchpad.net/maas/+bug/1405288) with isc-dhcp-server for devices where the BMC and host share a NIC (including the same MAC address), but this was even worse because on closer examination a different Client UID is being presented as part of the DHCPDISCOVER for the node each time. (Fortunately the NUC's BMC doesn't do this as well).

So I couldn't really find a solution online, but the answer was there all the time in the man page - there's a cute little option *ignore-client-uids true;* that ensures only the MAC address is used for DHCP lease matching, and not Client UID.  Turning this on means now that on each deploy the NUC receives the same IP address - and not just for the node, but also for the BMC - it works around the aforementioned bug as well.  Woohoo!

There's still one remaining problem, I can't seem to get a fixed IP address returned in the DHCPOFFER, I have to configure a dynamic pool instead (which is fine because this is a test network with limited nodes in it).  One to resolve another day...

