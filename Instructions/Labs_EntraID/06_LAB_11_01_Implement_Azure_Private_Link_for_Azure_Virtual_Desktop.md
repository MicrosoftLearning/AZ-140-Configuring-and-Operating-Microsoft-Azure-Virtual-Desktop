---
lab:
  title: 'Lab: Implement Azure Private Link for Azure Virtual Desktop'
  module: 'Module 1.1: Plan, implement, and manage networking for Azure Virtual Desktop'
  description: Implement Azure Private Link for Azure Virtual Desktop.
  duration: 60 minutes
  level: 400
  islab: true
  primarytopics:
    - Azure
    - Azure Private Link
    - Azure Virtual Desktop
---

# Lab - Implement Azure Private Link for Azure Virtual Desktop
# Student lab manual

## Lab dependencies

- An Azure subscription you will be using in this lab.
- A Microsoft Entra user account with the Owner role in the Azure subscription you will be using in this lab and with the permissions sufficient to join devices to the Entra tenant associated with that Azure subscription.
- The lab *Deploy host pools and session hosts by using the Azure portal (Entra ID)* completed

## Estimated Time

60 minutes

## Lab scenario

You have an existing Azure Virtual Desktop environment. You need to implement connection to the environment by using Azure Private Link. 

## Objectives
  
After completing this lab, you will be able to:

- Implement Azure Private Link for Azure Virtual Desktop

## Lab files

- None

## Instructions

### Exercise 1: Implement Azure Private Link for Azure Virtual Desktop
  
The main tasks for this exercise are as follows:

1. Re-register the Azure Virtual Desktop resource provider
1. Create an Azure virtual network subnet
1. Implement a private endpoint for connections to a host pool
1. Implement a private endpoint for feed download
1. Implement a private endpoint for initial feed discovery
1. Validate the private endpoint functionality
1. Allow public network access to a host pool and workspace

> **Note**: Azure Virtual Desktop has three workflows with three corresponding resource types to use with private endpoints. These workflows are:

- **Initial feed discovery**: allows RDP clients to discover all workspaces assigned to a user. To implement this workflow via Private Link, create a single private endpoint to the global sub-resource of a dedicated workspace with no registered application groups. Only one global private endpoint is supported across your Azure Virtual Desktop deployments.
- **Feed download**: allows RDP clients to download connection details for all workspaces that host the current user's application groups. To implement this workflow via a Private Link, you need to create a private endpoint for the feed sub-resource for each workspace you intend make available via the private endpoint.
- **Connections to host pools**: allows RDP clients and session hosts to connect to a host pool. To implement this workflow via a Private Link, you need to create a private endpoint for the connection sub-resource for each host pool you intend make available via the private endpoint.

> **Note**: You can implement these workflows in the following arrangements:

- All parts of the connection - initial feed discovery, feed download, and remote session connections for clients and session hosts - use private routes.
- Feed download and remote session connections for clients and session hosts use private routes, but initial feed discovery uses public routes. 
- Only remote session connections for clients and session hosts use private routes, but initial feed discovery and feed download use public routes.
- Both clients and session host VMs use public routes. Private Link isn't used in this scenario.

> **Note**: In this lab, you will implement the first arrangement.

#### Task 1: Re-register the Azure Virtual Desktop resource provider

> **Note**: Before you can use Private Link with Azure Virtual Desktop, you should re-register the **Microsoft.DesktopVirtualization** resource provider. 

1. If needed, from the lab computer, start a web browser, navigate to the Azure portal and sign in by providing credentials of a user account with the Owner role in the subscription you will be using in this lab.

    > **Note**: Use the credentials of the `User1-` account listed on the Resources tab on the right side of the lab session window.

1. From the lab computer, in the web browser displaying the Azure portal, search for and select **Subscriptions**, on the **Subscriptions** page, select the Azure subscription you are using in this lab, and, in the vertical navigation menu, in the **Settings** section, select **Resource providers**.
1. On the **Resource providers** tab, in the search text box, enter **Microsoft.DesktopVirtualization**, in the list of results, select the small circle to the left of the **Microsoft.DesktopVirtualization** entry, and then select **Re-register**.

    > **Note**: Wait for the re-registration process to complete. This typically takes less than 1 minute.

#### Task 2: Create an Azure virtual network subnet

> **Note**: You could use an existing subnet of an Azure virtual network to implement private endpoints in the lab scenario, but it is a common practice to use a dedicated subnet for this purpose.

1. From the lab computer, in the web browser displaying the Azure portal, search for and select **Virtual networks** and, on the **Virtual networks** page, select **az140-vnet11e**.
1. On the **az140-vnet11e** page, in the **Settings** section of the vertical navigation menu, select **Subnets**.
1. On the **az140-vnet11e \| Subnets** page, select **+ Subnet**.
1. In the **Add a subnet** pane, specify the following settings and select **Add** (leave other settings with their default values):

    |Setting|Value|
    |---|---|
    |Name|**pe-Subnet**|
    |Starting address|**10.20.255.0**|
    |Enable private subnet (no default outbound access)|Disabled|

1. On the **Subnets** page, select **pe-Subnet** and verify that **Enable private subnet (no default outbound access)** is cleared. If it is selected, clear it, select **Save**, and reopen **pe-Subnet** to confirm that the change persists.

    > [!IMPORTANT]
    > If the checkbox remains selected after you save the change, contact your instructor or lab support before you continue.

#### Task 3: Implement a private endpoint for connections to a host pool

1. From the lab computer, in the web browser displaying the Azure portal, search for and select **Azure Virtual Desktop**, on the **Azure Virtual Desktop** page, in the **Manage** section of the vertical navigation menu, select **Host pools** and, on the **Azure Virtual Desktop \| Host pools** page, select **az140-21-hp1**. 
1. On the **az140-21-hp1** page, in the vertical navigation menu, in the **Settings** section, select **Networking**.
1. On the **az140-21-hp1 \| Networking** page, select the **Private endpoint connections** tab and then, select **+ New private endpoint**.
1. On the **Basics** tab of the **Create a private endpoint** page, specify the following settings and select **Next : Resource >**:

    |Setting|Value|
    |---|---|
    |Subscription|The name of the Azure subscription you are using in this lab|
    |Resource group|**az140-11e-RG**|
    |Name|**az140-11-pehp1**|
    |Network Interface Name|**az140-11-pehp1-nic**|
    |Region|The name of the Azure region where you deployed your Azure Virtual Desktop environment|

1. On the **Resource** tab of the **Create a private endpoint** page, specify the following settings and select **Next : Virtual network >**:

    |Setting|Value|
    |---|---|
    |Target sub-resource|**connection**|

1. On the **Virtual network** tab of the **Create a private endpoint** page, specify the following settings and select **Next : DNS >** (leave other settings with their default values):

    |Setting|Value|
    |---|---|
    |Virtual network|**az140-vnet11e (az140-11e-RG)**|
    |Subnet|**pe-Subnet**|
    |Network policy for private endpoints|**Disabled**|
    |Private IP configuration|**Dynamically allocate IP address**|

1. On the **DNS** tab of the **Create a private endpoint** page, specify the following settings and select **Next : Tags >**:

    |Setting|Value|
    |---|---|
    |Integrate with private DNS zone|**Yes**|
    |Subscription|The name of the Azure subscription you are using in this lab|
    |Resource group|**az140-11e-RG**|

    > **Note**: This step will result in creation of a private DNS zone named **privatelink.wvd.microsoft.com**.

1. On the **Tags** tab of the **Create a private endpoint** page, select **Next : Review + create**.
1. On the **Review + create** tab of the **Create a private endpoint** page, select **Create**.

    > **Note**: Wait for the deployment to complete. The deployment might take about 3 minutes.

    > **Note**: You would need to create a private endpoint for the connection sub-resource for each host pool you want to use with Private Link.

#### Task 4: Implement a private endpoint for feed download

1. From the lab computer, in the web browser displaying the Azure portal, search for and select **Azure Virtual Desktop** and, on the **Azure Virtual Desktop** page, select **Workspaces**.
1. On the **Azure Virtual Desktop \| Workspaces** page, select **az140-21-ws1**.
1. On the **az140-21-ws1** page, in the vertical navigation menu, in the **Settings** section, select **Networking**.
1. On the **az140-21-ws1 \| Networking** page, select the **Private endpoint connections** tab and then, select **+ New private endpoint**.
1. On the **Basics** tab of the **Create a private endpoint** page, specify the following settings and select **Next : Resource >**:

    |Setting|Value|
    |---|---|
    |Subscription|The name of the Azure subscription you are using in this lab|
    |Resource group|**az140-11e-RG**|
    |Name|**az140-11-pefeeddwnld**|
    |Network Interface Name|**az140-11-pefeeddwnld-nic**|
    |Region|The name of the Azure region where you deployed your Azure Virtual Desktop environment|

1. On the **Resource** tab of the **Create a private endpoint** page, specify the following settings and select **Next : Virtual network >**:

    |Setting|Value|
    |---|---|
    |Target sub-resource|**feed**|

1. On the **Virtual network** tab of the **Create a private endpoint** page, specify the following settings and select **Next : DNS >** (leave other settings with their default values):

    |Setting|Value|
    |---|---|
    |Virtual network|**az140-vnet11e (az140-11e-RG)**|
    |Subnet|**pe-Subnet**|
    |Network policy for private endpoints|**Disabled**|
    |Private IP configuration|**Dynamically allocate IP address**|

1. On the **DNS** tab of the **Create a private endpoint** page, specify the following settings and select **Next : Tags >**:

    |Setting|Value|
    |---|---|
    |Integrate with private DNS zone|**Yes**|
    |Subscription|The name of the Azure subscription you are using in this lab|
    |Resource group|**az140-11e-RG**|

    > **Note**: This step will leverage the private DNS zone named **privatelink.wvd.microsoft.com** you created in the previous task.

1. On the **Tags** tab of the **Create a private endpoint** page, select **Next : Review + create**.
1. On the **Review + create** tab the **Create a private endpoint** page, select **Create**.

    > **Note**: Do not wait for the deployment to complete but instead proceed to the next task. The deployment might take about 1 minute.

    > **Note**: You would need to a create private endpoint for the feed sub-resource for each workspace you want to use with Private Link.

#### Task 5: Implement a private endpoint for initial feed discovery

> [!IMPORTANT]
> Use a separate workspace for initial feed discovery. Public access restrictions are ignored on the workspace that hosts the **global** sub-resource. Keep application groups on **az140-21-ws1**, where you can restrict feed download to private access. For more information, see [Azure Private Link with Azure Virtual Desktop](/en-us/azure/virtual-desktop/private-link-overview#supported-scenarios).

1. From the lab computer, in the web browser displaying the Azure portal, search for and select **Azure Virtual Desktop** and, on the **Azure Virtual Desktop** page, select **Workspaces**.
1. On the **Azure Virtual Desktop \| Workspaces** page, select **Create**. On **Basics**, specify the following settings and select **Next: Application groups**:

    |Setting|Value|
    |---|---|
    |Subscription|The name of the Azure subscription you are using in this lab|
    |Resource group|**az140-11e-RG**|
    |Workspace name|**az140-11-wsfeeddisc**|
    |Location|The name of the Azure region where you deployed your Azure Virtual Desktop environment|

1. On **Application groups**, verify that **Register application groups** is set to **No**, and select **Review + create**. After validation passes, select **Create**.
1. Wait for the workspace deployment to complete and select **Go to resource**.
1. On the **az140-11-wsfeeddisc** page, in the vertical navigation menu, in the **Settings** section, select **Networking**.
1. On the **az140-11-wsfeeddisc \| Networking** page, select the **Private endpoint connections** tab and then, select **+ New private endpoint**.
1. On the **Basics** tab of the **Create a private endpoint** page, specify the following settings and select **Next : Resource >**:

    |Setting|Value|
    |---|---|
    |Subscription|The name of the Azure subscription you are using in this lab|
    |Resource group|**az140-11e-RG**|
    |Name|**az140-11-pefeeddisc**|
    |Network Interface Name|**az140-11-pefeeddisc-nic**|
    |Region|The name of the Azure region where you deployed your Azure Virtual Desktop environment|

1. On the **Resource** tab of the **Create a private endpoint** page, specify the following settings and select **Next : Virtual network >**:

    |Setting|Value|
    |---|---|
    |Target sub-resource|**global**|

1. On the **Virtual network** tab of the **Create a private endpoint** page, specify the following settings and select **Next : DNS >** (leave other settings with their default values):

    |Setting|Value|
    |---|---|
    |Virtual network|**az140-vnet11e (az140-11e-RG)**|
    |Subnet|**pe-Subnet**|
    |Network policy for private endpoints|**Disabled**|
    |Private IP configuration|**Dynamically allocate IP address**|

1. On the **DNS** tab of the **Create a private endpoint** page, specify the following settings and select **Next : Tags >**:

    |Setting|Value|
    |---|---|
    |Integrate with private DNS zone|**Yes**|
    |Subscription|The name of the Azure subscription you are using in this lab|
    |Resource group|**az140-11e-RG**|

    > **Note**: This step will will result in creation of a private DNS zone named **privatelink-global.wvd.microsoft.com**.

1. On the **Tags** tab of the **Create a private endpoint** page, select **Next : Review + create**.
1. On the **Review + create** tab the **Create a private endpoint** page, select **Create**.

    > **Note**: Wait for all three private endpoint deployments to complete before you proceed to the next task. The final deployment might take about 1 minute.

#### Task 6: Validate the private endpoint functionality

> [!IMPORTANT]
> Before you disable public access, wait for all three private endpoint deployments to complete. On each target resource's **Networking** > **Private endpoint connections** tab, verify that **Connection state** is **Approved** for its private endpoint.

1. From the lab computer, in the web browser displaying the Azure portal, search for and select **Azure Virtual Desktop** and, on the **Azure Virtual Desktop** page, select **Workspaces**.
1. On the **Azure Virtual Desktop \| Workspaces** page, select **az140-21-ws1**.
1. On the **az140-21-ws1** page, in the vertical navigation menu, in the **Settings** section, select **Networking**.
1. On the **az140-21-ws1 \| Networking** page, on the **Public access** tab, select the option **Disable public access and use private access**, and then select **Save**.
1. Wait for the update to complete, select **Overview**, and return to **Networking** > **Public access**. Verify that **Disable public access and use private access** remains selected. If the update fails or this selection doesn't persist, contact your instructor or lab support before you continue.
1. From the lab computer, in the web browser displaying the Azure portal, search for and select **Azure Virtual Desktop**, on the **Azure Virtual Desktop** page, in the **Manage** section of the vertical navigation menu, select **Host pools** and, on the **Azure Virtual Desktop \| Host pools** page, select **az140-21-hp1**. 
1. On the **az140-21-hp1** page, in the vertical navigation menu, in the **Settings** section, select **Networking**.
1. On the **RDP shortpath** tab, record the current value of each setting so you can restore it in Task 7. Apply the following settings, select **Save**, and wait for the update to complete:

    |Setting|Value|
    |---|---|
    |RDP shortpath for managed networks|**Disabled**|
    |RDP shortpath for managed networks (STUN)|**Disabled**|
    |RDP shortpath for public networks (via STUN)|**Disabled**|
    |RDP shortpath for public networks (via TURN/Relay)|**Disabled**|

    > **Note**: This lab uses TCP reverse connect through Private Link. The portal rejects private access with UDP opt-in disabled if Shortpath options remain enabled or set to **Default**.

1. On the **Public access** tab, select **Disable public access and use private access**, verify that **Allow Direct UDP network path with Private Link** is cleared, and select **Save**.
1. Wait for the update to complete, select **Overview**, and return to **Networking**. On **Public access**, verify that **Disable public access and use private access** remains selected and the UDP checkbox remains cleared. On **RDP shortpath**, verify that all four settings remain **Disabled**.

    > [!IMPORTANT]
    > Save the changes on each tab separately. Saving **RDP shortpath** doesn't save a selection on **Public access**. If an update fails or the required workspace or host pool settings don't persist, contact your instructor or lab support before you continue.

1. On the **az140-21-hp1** page, in the **Manage** section of the vertical navigation menu, select **Session hosts**.
1. Select all session hosts and select **Restart** in the toolbar. Confirm the restart and wait until all session hosts report **Available**.

    > **Note**: Restart the session hosts after you change the host pool's network access settings so the Azure Virtual Desktop agents reconnect through the private endpoint.

    > **Note**: To validate the private endpoint functionality, an RDP client needs to be connected to a network that has private connectivity to the Azure virtual network containing subnet hosting the private endpoints you created earlier in this lab. To simulate this scenario, you will create another subnet in the same virtual network used to create private endpoints and deploy an Azure VM running Windows 11 into that subnet.

1. From the lab computer, in the web browser displaying the Azure portal, search for and select **Virtual networks** and, on the **Virtual networks** page, select **az140-vnet11e**.
1. On the **az140-vnet11e** page, in the **Settings** section of the vertical navigation menu, select **Subnets**.
1. On the **az140-vnet11e \| Subnets** page, select **+ Subnet**.
1. In the **Add a subnet** pane, specify the following settings and select **Add** (leave other settings with their default values):

    |Setting|Value|
    |---|---|
    |Name|**client-Subnet**|
    |Starting address|**10.20.2.0**|
    |Enable private subnet (no default outbound access)|Disabled|

1. On the **Subnets** page, select **client-Subnet** and verify that **Enable private subnet (no default outbound access)** is cleared. If it is selected, clear it, select **Save**, and reopen **client-Subnet** to confirm that the change persists.

    > [!IMPORTANT]
    > Private Link doesn't provide outbound internet access for client sign-in or software downloads. If the checkbox remains selected after you save the change, contact your instructor or lab support before you deploy the client VM.

1. From the lab computer, in the web browser displaying the Azure portal, search for and select **Virtual machines**, on the **Virtual machines** page, select **+ Create** and, in the drop-down list, select **Azure virtual machine**.
1. On the **Basics** tab of the **Create a virtual machine** page, specify the following settings (leave other settings with their default values) and select **Next : Disks >**:

    |Setting|Value|
    |---|---|
    |Subscription|The name of the Azure subscription you are using in this lab|
    |Resource group|The name of a new resource group **az140-111e-RG**|
    |Virtual machine name|**az140-111e-vm0**|
    |Region|The name of the Azure region where you deployed your Azure Virtual Desktop environment|
    |Availability options|**No infrastructure redundancy required**|
    |Security type|**Standard**|
    |Image|**Windows 11 Pro, version 26H2 - x64 Gen2**|
    |Size|**Standard_D2s_v5**|
    |Username|Any valid user name of your choice|
    |Password|Any valid password of your choice|
    |Public inbound ports|**None**|
    |Licensing|Enable the checkbox|

    > [!NOTE]
    > Use **Standard_D2s_v5** first. If the size is unavailable or deployment fails because of quota or capacity limits, select **Standard_D2s_v6**. If that size is also unavailable or fails for the same reason, select **Standard_D2s_v7**. Only use a fallback size that the portal lists as compatible with the selected image. If deployment still fails, contact your instructor or lab support and provide the deployment error.

    > **Note**: The password should be at least 12 characters in length and consist of a combination of lower-case characters, upper-case characters, digits, and special characters. For details, refer to the information about [the password requirements when creating an Azure VM](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/faq#what-are-the-password-requirements-when-creating-a-vm-).

1. On the **Disks** tab of the **Create a virtual machine** page, set the **OS disk type** to **Standard HDD (locally-redundant storage)** and select **Next : Networking >**.
1. On the **Networking** tab of the **Create a virtual machine** page, specify the following settings (leave other settings with their default values):

    |Setting|Value|
    |---|---|
    |Virtual network|**az140-vnet11e**|
    |Subnet|**client-Subnet**|
    |Public IP|**(new) az140-111e-vm0-ip**|
    |NIC network security group|**Advanced**|

1. On the **Networking** tab of the **Create a virtual machine** page, next to the **Configure network security group** drop-down list, select **Create new**.
1. On the **Create network security group** page, delete the pre-created inbound rule **1000: default-allow-rdp** and then select **+ Add an inbound rule**.
1. In the **Add inbound security rule** pane, in the **Source** drop-down list, select **My IP address** to identify the public IP address representing your connection to the internet.
1. In the **Add inbound security rule** pane, specify the following settings (leave other settings with their default values), and then select **Add**:

    |Setting|Value|
    |---|---|
    |Source|**IP Addresses**|
    |Source IP addresses/CIDR ranges|Leave unchanged (this should still contain your public IP address)|
    |Source port ranges|*|
    |Destination|**Any**|
    |Service|**RDP**|
    |Action|**Allow**|
    |Priority|**300**|
    |Name|**AllowCidrBlockRDPInbound**|

1. Back on the **Create network security group** page, select **OK**.
1. Back on the **Networking** tab of the **Create a virtual machine** page, select **Next : Management >**:
1. On the **Management** tab of the **Create a virtual machine** page, specify the following settings (leave other settings with their default values), and then select **Next : Monitoring >**:

    |Setting|Value|
    |---|---|
    |Enable basic plan for free|disabled|
    |Patch orchestration options|**Manual updates**|

1. On the **Monitoring** tab of the **Create a virtual machine** page, specify the following settings (leave other settings with their default values), and then select **Review + create**:

    |Setting|Value|
    |---|---|
    |Boot diagnostics|**Disable**|

1. On the **Review + create** tab of the **Create a virtual machine** page, select **Create**.

    > **Note**: Wait for the deployment to complete. The deployment might take about 5 minutes.

1. From the lab computer, in the web browser displaying the Azure portal, search for and select **Virtual machines**, on the **Virtual machines** page, select **az140-111e-vm0**.
1. On the **az140-111e-vm0** page, select **Connect** and, in the drop-down menu, select **Connect**.
1. On the **az140-111e-vm0 \| Connect** page, in the **Most common** section, select **Download RDP file**.
1. In the **Download** pop-up window, select **Keep** and then select **Open file**.
1. When prompted, select **Connect** and then, in the **Windows Security** dialog box, enter the user name and password you specified when deploying the Azure VM.
1. When prompted for confirmation, select **Connect** again.
1. Within the Remote Desktop session to **az140-111e-vm0**, choose and accept your preferred privacy settings.
1. Within the Remote Desktop session to **az140-111e-vm0**, start Microsoft Edge and navigate to [What's new in Windows App](https://learn.microsoft.com/en-us/windows-app/whats-new?tabs=windows#latest-release). In the **Latest release** section for **Windows**, select **Windows 64-bit** in the **Public** release row.
1. Within the same Remote Desktop session, open File Explorer, navigate to **Downloads**, and open the downloaded `.msix` file. In **App Installer**, verify that the app is **Windows App** from Microsoft, and select **Install**. If Windows App is already installed, open it.

    > [!IMPORTANT]
    > If installation is blocked by the lab environment, contact your instructor or lab support.

1. Open **Windows App** within **az140-111e-vm0**, select **Sign in**, and sign in with the `User2` Entra ID credentials listed on the **Resources** tab in the lab interface. If Windows App is already signed in with another account, select the account profile picture in the top-right corner, and then select **Sign in with another account**.

   > **Note**: Select the user account which is the member of the Entra group with the **AVD-RemoteApp** prefix.

1. If prompted to add the account to Windows, choose the option to sign in to this app only. If the Windows App tour appears, select **Skip**.
1. Select **Apps** and verify that **Command Prompt**, **Microsoft Word**, **Microsoft Excel**, and **Microsoft PowerPoint** appear.
1. Select **Command Prompt** to connect.
1. When prompted for session credentials, use the same `User2` Entra ID account that you used to sign in to Windows App.
1. Verify that a **Command Prompt** window appears shortly afterwards. 
1. At the Command Prompt, type **logoff** and press the **Enter** key to log off from the current Remote App session.

   > **Note**: Optionally, you might consider attempting to subscribe to the feed and connect to The Azure Virtual Desktop workspace from the lab computer to validate that this connection will fail. 

#### Task 7: Allow public network access to a host pool and workspace

1. From the lab computer, in the web browser displaying the Azure portal, search for and select **Azure Virtual Desktop** and, on the **Azure Virtual Desktop** page, select **Workspaces**.
1. On the **Azure Virtual Desktop \| Workspaces** page, select **az140-21-ws1**.
1. On the **az140-21-ws1** page, in the vertical navigation menu, in the **Settings** section, select **Networking**.
1. On the **az140-21-ws1 \| Networking** page, on the **Public access** tab, select the option **Enable public access from all networks**, and then select **Save**.
1. Wait for the update to complete, select **Overview**, and return to **Networking** > **Public access**. Verify that **Enable public access from all networks** remains selected.
1. From the lab computer, in the web browser displaying the Azure portal, search for and select **Azure Virtual Desktop**, on the **Azure Virtual Desktop** page, in the **Manage** section of the vertical navigation menu, select **Host pools** and, on the **Azure Virtual Desktop \| Host pools** page, select **az140-21-hp1**. 
1. On the **az140-21-hp1** page, in the vertical navigation menu, in the **Settings** section, select **Networking**.
1. On the **az140-21-hp1 \| Networking** page, on the **Public access** tab, select the option **Enable public access from all networks**, and then select **Save**.
1. Wait for the update to complete. On **RDP shortpath**, restore the four values you recorded in Task 6, select **Save**, and wait for the update to complete.
1. Select **Overview** and return to **Networking**. Verify that public access is enabled and the four Shortpath settings match the values you recorded. If the required settings don't persist, contact your instructor or lab support before you continue.
1. In the **Manage** section of the vertical navigation menu, select **Session hosts**. Select all session hosts, select **Restart**, and confirm the restart. Wait until all session hosts report **Available**.
