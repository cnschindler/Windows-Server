# Practice: NIC teaming

## Required VMs

* VN1-SRV1
* PM-SRV1
* CL1

## Task

On PM-SRV20, add a second network adapter, configure the network adapters in a team and assign it the IP address 10.1.200.26.

## Instructions

Perform this task on the CL1.

1. Open **Hyper-V Manager**.
1. In Hyper-V Manager, click on **PM-SRV1**.
1. Under Virtual Machines, in the context menu of **PM-SRV20**, click **Settings...**
1. In Settings for PM-SRV20, click on **Add Hardware**, select **Network Adapter** from the menu in the right hand side and click **Add**
1. Click on the first **Network Adapter** and make sure that it is connected to the virtual switch **External**
1. Expand the network adapter and click **Advanced Features**.
1. Under **NIC Teaming** (you might have to scroll down), activate **Enable this network adapter to be part of a team in guest operating system**.
1. Repeat steps 5 to 7 for the second network adapter
1. Open **Server Manager**.
1. In Server Manager, click **All Servers**.
1. Under All Servers, in the context-menu of **PM-SRV20**, click **Configure NIC Teaming**.
1. In NIC Teaming, under **TEAMS**, click **TASKS**, **New Team**.
1. In NIC Teaming, under **Team name**, type **Team1**. Under **Member adapters**, activate **Ethernet 2**. Click **Additional Properties**. Review the additional properties and click **OK**.

    > Leave at least one adapter out of the team to not loose the remote connection to the server.

1. Close **NIC Teaming**.
1. Close **Server Manager**.
1. Open **Terminal**.
1. Open a CIM session to **PM-SRV20**.

    ````powershell
    $cimSession = New-CimSession PM-SRV20
    ````

1. Assign IP address **10.1.200.26/24** and default gateway **10.1.200.1** to **Team1**.

    ````powershell
    $interfaceAlias = 'Team1'
    New-NetIPAddress `
        -InterfaceAlias $interfaceAlias `
        -IPAddress 10.1.200.26 `
        -PrefixLength 24 `
        -DefaultGateway 10.1.200.1 `
        -AddressFamily IPv4 `
        -CimSession $cimSession
    ````

1. Set the DNS server address **10.1.1.8** for **Team1**.

    ````powershell
    Set-DnsClientServerAddress `
        -InterfaceAlias $interfaceAlias `
        -ServerAddresses 10.1.1.8 `
        -CimSession $cimSession
    ````

1. Remove the CIM session.

    ````powershell
    Remove-CimSession $cimSession
    ````

1. Clear the DNS client cache.

    ````powershell
    Clear-DnsClientCache
    ````

1. Open **Server Manager**.
1. In Server Manager, click **All Servers**.
1. Under All Servers, in the context-menu of **PM-SRV20**, click **Configure NIC Teaming**.
1. In NIC Teaming, under **TEAMS**, click **Perimeter**. Under **ADAPTERS AND INTERFACES**, on tab **Network Adapters**, under **Available to be added to a team (1)**, in the context-menu of **Ethernet**, click **Add to Team "Perimeter"**.
