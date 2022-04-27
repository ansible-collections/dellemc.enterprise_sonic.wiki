Welcome to the dellemc.enterprise_sonic wiki!

# Branching strategy overview

## `1.x` branch: Support for Dell Enterprise SONiC "3.x" Releases: 

This branch provides Ansible support for Dell Enterprise SONiC features deployed in SONiC releases from 3.0 - 3.5 (including minor releases within each of the "major" 3.x releases). Bug fixes for existing functionality and minor functionality enhancements will also be provided on this branch.
* Current content: (Release 1.1.0)
    * Resource  modules (listed below) providing REST API support for an initial "high priority" subset of configuration commands deployed in Dell SONiC Enterprise 3.x releases.
    * CLI support for all deployed configuration and exec/show commands.
    * Current Ansible Resource Modules
        *  sonic_api
        * sonic_bgp
        * sonic_bgp_af
        * sonic_bgp_communities
        * sonic_bgp_ext_communities
        * sonic_bgp_neighbors
        * sonic_bgp_neighbors_af
        * sonic_command (CLI commands)
        * sonic_config  (CLI commands)
        * sonic_facts
        * sonic_interfaces
        * sonic_l2_interfaces
        * sonic_l3_interfaces
        * sonic_lag_interfaces
        * sonic_mclag
        * sonic_port_breakout
        * sonic_radius_server
        * sonic_system
        * sonic_tacacs_server
        * sonic_users
        * sonic_vlans
        * sonic_vrfs
        * sonic_vxlans

## `main` (development) branch: (initial branch for 2.x releases)
This branch provides Ansible REST API support for Dell Enterprise SONiC features deployed in SONiC releases with "4.x.y" release numbers, starting with SONiC 4.0.0. Additional new resource module support for Ansible-based REST APIs and major feature enhancements will also be provided on this branch, along with bug fixes for existing functionality.

# Roadmap: Upcoming Releases and Proposed Content

* Upcoming release(s):

    *   Release 1.1.1: (bug fixes and minor functionality enhancements)
        * REST API support for BGP neighbor "authorization password" and "description" attributes
        * Bug fix for handling of CLI commands (exec or configuration) involving a "prompt" and "answer" sequence

    * Release 2.0.0: (SONiC Enterprise 4.0 support)
        * OC Yang compliant REST APIs
        * Additional configuration attributes for BGP
        * "Prefix list" resource module and related BGP configuration commands
        * "Static routes" resource module
        * Support for the "--diff" option in Ansible playbook CLI invocation
        * Bug fixes for already existing functionality

    * Release 2.1.0: (SONiC Enterprise 4.1 support)
        * NTP resource module
        * Route Map resource module and related BGP configuration commands
        * Syslog resource  module
        * "Management VRF" resource module
        * Vlan range support for playbooks
        * Playbook support for "Replaced" and "Overidden" state options
        * BGP L2VPN EVPN RD/RT configuration support

    