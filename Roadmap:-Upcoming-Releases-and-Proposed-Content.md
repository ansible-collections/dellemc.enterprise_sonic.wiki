# Roadmap: Upcoming Releases and Proposed Content

## Upcoming releases:

* Release 1.1.1: (bug fixes and minor functionality enhancements)
    * REST API support for BGP neighbor "authorization password" and "description" attributes
    * Bug fix for handling of CLI commands (exec or configuration) involving a "prompt" and "answer" sequence

* Release 2.0.0: (SONiC Enterprise 4.0 support)
    * OC Yang compliant REST APIs
    * Additional configuration attributes for BGP
    * "Prefix list" resource module and related BGP configuration commands
    * "Static routes" resource module
    * NTP resource module
    * Bug fixes for already existing functionality

* Release 2.1.0: (SONiC Enterprise 4.1 support)
    * Route Map resource module and related BGP configuration commands
    * Syslog resource  module
    * "Management VRF" resource module
    * Support for the "--diff" option in Ansible playbook CLI invocation
    * Vlan range support for playbooks
    * Playbook support for "Replaced" and "Overidden" state options
    * BGP L2VPN EVPN RD/RT configuration support