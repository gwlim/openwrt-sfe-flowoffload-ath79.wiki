# SFE & Flow Offload which do I choose?

SFE and Flow Offload are functionally equivalent.

They do the same thing, bypass some network translation layers for traffic that is allowed so it is faster.

You will not get X2 the performance if you enable both at the same time.

I included both because some people like SFE while others like Flow Offload, it is a new feature that LEDE 17 does not have made by Openwrt developers.

It is up to you to decide which you want therefore it is disabled by default so users can choose.

However between SFE and Flow Offload I benchmarked, one is faster on TP-Link WR1043NDv1.

To enable SFE start the Service in SYSTEM -> STARTUP

To enable Flow Offload check enable Flow Offload in NETWORK -> Firewall

# Missing cake queuing discipline, sqm scripts installed (sqm-scripts, luci-app-sqm) ?

Go to SYSTEM- > STARTUP
ENABLE and START SQM
Then go to luci-sqm and choose CAKE

# Unable to install kernel modules, kernel module loading errors ?

Download and extract the kernel modules included in the firmware folder, upload to the /tmp directory in the router and install from there.
Due to kernel hardening and optimization options openwrt kmods are not compatible so the compatible kernel modules are included in a tar.gz file.