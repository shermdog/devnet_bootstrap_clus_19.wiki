## Puppet’s Secret Agent(less) Approach to Network Automation on IOS-XE [DEVWKS-1019]
Tuesday, June 11, 09:00 AM - 09:45 AM  
SDCC - Sails Pavilion, DevNet Workshop 5

Wednesday, June 12, 01:00 PM - 01:45 PM  
SDCC - Sails Pavilion, DevNet Workshop 5

### Objectives
The objectives of this workshop are:
* Provide brief introduction to Puppet
* Demonstrate how Puppet uses declarative intent for configuration management
* Deep dive into agentless Puppet
* Use Puppet Bolt for activities such as state validation and configuration persistence

### Workshop participation
The workshop provides equipment for 8 participants per day and leverages Cisco's [DevNet Sandbox](https://developer.cisco.com/site/sandbox/) environment.

Additional participants are welcome to join but will be required to reserve their own [Sandbox](https://devnetsandbox.cisco.com/RM/Diagram/Index/1b83c4bf-f63e-4e4b-9119-9b385751f1b6?diagramType=Topology) and perform [bootstrapping](#bootstrapping).

To participate with your own equipment please come prepared with:
* Computer with WiFi capability
* [Cisco AnyConnect](https://devnetsandbox.cisco.com/Docs/VPN_Access/AnyConnect_Installation_Guide.pdf) or OpenConnect VPN client installed
* SSH client
* [Modern web browser](https://puppet.com/docs/pe/latest/installing/supported_browsers.html)

___
## Workshop Instructions
The following are the step-by-step instructions for the workshop.  This is an instructor led workshop and instructor talking points are included in blockquotes.
>Instructor talking point

### Set up connection to DevNet Sandbox
Using AnyConnect information provided connect to the lab environment.  [Connection Guide](https://devnetsandbox.cisco.com/Docs/VPN_Access/AnyConnect_Connection_Guide.pdf)

### Login to Puppet Enterprise and CSR1000V
Puppet Enterprise Web Console
  * Address: **[https://10.10.20.20](https://10.10.20.20)**
  * Username: **admin**
  * Password: **puppet123**

Puppet Enterprise Shell (SSH)
  * IP: **10.10.20.20**
  * Username: **root**
  * Password: **cisco123**

CSR1000V CLI (SSH)
  * IP: **10.10.20.48**
  * Username: **cisco**
  * Password: **cisco_1234!**