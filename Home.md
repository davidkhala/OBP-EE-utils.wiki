Welcome to the OBP-EE-utils wiki!

## Tips

- All repository files under `/etc/yum.repos.d` is disabled (preventing accidental yum update)
- Pop up title `Create Instance` -> Section `Cluster Configuration` -> `Platform Host` cannot be `localhost`
    - it have to use FQDNs, like Internal FQDN on OCI instance details



## Compatibility
|release | base OS | 
| ---- | ---- | 
| 19.3 | Oracle Linux 7.9 | 
| 21.1.2 | Oracle Linux 7.7| 
- Hardware
  - 4 CPUs, 16GB memory, 500GB storage
- Virtual Machine Hosting Software
  - Oracle VirtualBox v5.x, v6.x
  - Oracle Linux Virtualization Manager
  - VMWare Workstation
  - VMWare ESXi v6.7+
- If OS is Microsoft Windows, please disable Hyper-V
- VM and host datetime must be sync
- [BUG][19r] Cannot be run on more than 1 CPU core 
## Best practice for production usage
- Authentication server
  - OpenLDAP 2.4.44+
  - Oracle Internet/Unified Directory 12.2.1+
  - Microsoft Active Directory with a single domain (2016 server or later)
- An external TCP load balancer
## Exposed ports
- `22`        : ssh
- `389`,`636` : local LDAP server
- `443`       : Docker Registry?
- `2375`      : Docker Daemon
- `2377`,`7946`: Docker Swarm
- `7070`      : Control plane UI (http) 
- `7443`      : Control plane UI (https) 
- `8080`      : Component manager
- `10000-10200`: load balancer for containers (peer, orderer)

