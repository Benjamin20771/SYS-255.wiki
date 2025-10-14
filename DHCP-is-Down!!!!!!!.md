# DHCP is Down!!!!

## Summary
DHCP has been taken down, and now I need to recreate it. I first went to my AD02 and went to the new FS01 server on my server manager. I then added DHCP to the FS and DHCP tools to my AD. Then you set up the DHCP on the FS01 server after you click on the tools at the top. Go through the instructions and add any IP ranges or IPs needed. It should then auto-setup.

## Troubleshooting
### Challenge #1: Adding DHCP to the AD server.
* I accidentally added the DHCP server to my AD server, which is terrible
### Solution: Remove roles and features 
* Go to Roles and Features and remove it, and restart the system.

## Things learned
* You can add DHCP to Windows member servers.
* Don't try and combine two servers
* Have fun when learning

## Conclusion
This was a really fun troubleshooting lab, and I really enjoyed how it was stressful, but trusting my own skills made me eventually learn what to do. I had a lot of fun with this, even if it was hard, but challenges mean learning. This is a very short lab journal due to me focusing more on the ticket itself.


