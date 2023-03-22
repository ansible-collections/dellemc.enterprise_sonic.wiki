## Current releases

* Release 1.1.1: (bug fixes and minor functionality enhancements)
    * REST API support for BGP neighbor "authorization password" and "description" attributes
    * Bug fix for handling of CLI commands (exec or configuration) involving a "prompt" and "answer" sequence

* Release 2.0.0: (Enterprise SONiC 4.0 support)
    * OC Yang compliant REST APIs
    * Additional configuration attributes for BGP
    * "Prefix list" resource module and related BGP configuration commands
    * "Static routes" resource module
    * NTP resource module
    * Bug fixes for already existing functionality

## Upcoming releases

* Release 2.1.0: (Additional feature support)
    * Route Map resource module and related BGP configuration commands
    * Syslog ("Logging") resource  module
    * "Management VRF" configuration support
    * Vlan range support for l2_interfaces
    * Playbook support for "Replaced" and "Overidden" state options
    * BGP L2VPN EVPN RD/RT configuration support

* Release 2.2.0: (Additional feature support)
    * Support for the "--diff" option in Ansible playbook CLI invocation
    * Vlan range support for additional resource modules (vlans, mclag)