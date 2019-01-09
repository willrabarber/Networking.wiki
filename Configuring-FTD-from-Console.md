Setting up a new FTD via Console

    - Login with default credentials (admin/Admin123)

    - Accept the EULA

    - Set admin password

    - Select IPv4

    - Select manual address

    - Configure IP address

    - Configure subnet mask

    - Configure gateway

    - Set DNS servers
    - Set domain


    - Say no to manage device locally

    - Select routed mode

    - Check for manager configuration with 'show managers' there should be none configured
    - Configure the manager with 'configure manager add [ip_address] [registration_key]

    - Check manager configuration with 'show manager'


Adding Device to FMC

From FTD

configure manager add 192.168.26.126 [key]

From FMC

Devices - Device Management - Add Device


configure network ipv4 manual 192.168.26.3 255.255.255.0 192.168.26.1

Removing from HA pair

Configure manage local

configure high-availability disable
