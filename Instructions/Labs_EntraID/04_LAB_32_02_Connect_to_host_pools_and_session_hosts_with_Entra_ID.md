---
lab:
  title: 'Lab: Connect to session hosts (Entra ID)'
  module: 'Module 3.2: Plan and implement user experience and client settings'
  description: Validate the functionality of Microsoft Entra joined Azure Virtual Desktop session hosts by connecting to them from a Windows client which is not Microsoft Entra-joined or registered.
  duration: 20 minutes
  level: 300
  islab: true
---

# Lab - Connect to session hosts (Entra ID)
# Student lab manual

## Lab dependencies

- An Azure subscription you will be using in this lab.
- A Microsoft Entra user account with the Owner or Contributor role in the Azure subscription you will be using in this lab and with the permissions sufficient to join devices to the Entra tenant associated with that Azure subscription.
- The lab *Deploy host pools and session hosts by using the Azure portal (Entra ID)* completed
- The lab *Manage host pools and session hosts by using the Azure portal (Entra ID)* completed

## Estimated Time

20 minutes

## Lab scenario

You have an existing Azure Virtual Desktop environment containing Entra joined session hosts. You need to validate their functionality by connecting to them from a Windows 11 client which is not Microsoft Entra-joined or registered.

## Objectives
  
After completing this lab, you will be able to:

- Validate the functionality of Microsoft Entra joined Azure Virtual Desktop session hosts by connecting to them from a Windows client which is not Microsoft Entra-joined or registered.

## Lab files

- None

## Instructions

### Exercise 1: Validate the functionality of Microsoft Entra joined Azure Virtual Desktop session hosts by connecting to them from a Windows 11 client
  
The main tasks for this exercise are as follows:

1. Adjust RDP properties of the Azure Virtual Desktop host pool
1. Install Windows App on a Windows 11 computer
1. Connect to an Azure Virtual Desktop workspace
1. Test Azure Virtual Desktop apps


#### Task 1: Adjust RDP properties of the Azure Virtual Desktop host pool

> **Note**: The RDP settings you implemented in the previous lab provide the optimal user experience (via support for single sign-on), however, this requires additional changes described in [Configure single sign-on for Azure Virtual Desktop using Microsoft Entra ID authentication](https://learn.microsoft.com/en-us/azure/virtual-desktop/configure-single-sign-on). Without these changes, by default, authentication is supported providing that the client computer satisfies one of the following criteria:

- It is Microsoft Entra joined to the same Microsoft Entra tenant as the session host
- It is Microsoft Entra hybrid joined to the same Microsoft Entra tenant as the session host
- It is Microsoft Entra registered to the same Microsoft Entra tenant as the session host

Since none of these criteria apply to the lab computer, it is necessary to add `targetisaadjoined:i:1` as a custom RDP property to the host pool.

1. If needed, from the lab computer, start a web browser, navigate to the Azure portal and sign in by providing credentials of a user account with the Owner role in the subscription you will be using in this lab.

    > **Note**: Use the credentials of the `User1-` account listed on the Resources tab on the right side of the lab session window.

1. In the web browser displaying the Azure portal, on the **az140-21-hp1** Azure Virtual Desktop host pool page, in the in the vertical menu bar, in the **Settings** section, select the **RDP Properties** entry.
1. On the **az140-21-hp1 \| RDP Properties** page, select the **Advanced** tab. 
1. On the **Advanced** tab of the **az140-21-hp1 \| RDP Properties** page, in the **RDP Properties** text box, add the following property if it isn't already present. Separate it from other properties with a semicolon (`;`):

    ```txt
    targetisaadjoined:i:1
    ```

1. In the **RDP Properties** text box, remove the existing `enablerdsaadauth` property, including its value and separator, if present. The single sign-on setting from the previous lab appears as:

    ```txt
    enablerdsaadauth:i:1
    ```

1. On the **az140-21-hp1 \| RDP Properties** page, select **Save**.

#### Task 2: Install Windows App on a Windows 11 computer

1. From the lab computer, start a web browser and navigate to [What's new in Windows App](https://learn.microsoft.com/en-us/windows-app/whats-new?tabs=windows#latest-release). In the **Latest release** section for **Windows**, select **Windows 64-bit** in the **Public** release row to download the Windows App installer.
1. Open File Explorer, navigate to **Downloads**, and open the downloaded `.msix` file. In **App Installer**, verify that the app is **Windows App** from Microsoft, and select **Install**. If Windows App is already installed, open it.
1. After installation completes, open **Windows App**.

   > [!IMPORTANT]
   > If installation is blocked by the lab environment, contact your instructor or lab support.

#### Task 3: Connect to an Azure Virtual Desktop workspace

1. On the lab computer, in **Windows App**, select **Sign in** and sign in with the `User1` Entra ID credentials listed on the **Resources** tab in the lab interface. If Windows App is already signed in with another account, select the account profile picture in the top-right corner, and then select **Sign in with another account**.

   > **Note**: Select the user account which is the member of the Entra group with the **AVD-DAG** prefix.

1. If prompted to add the account to Windows, choose the option to sign in to this app only. Don't register or enroll the lab computer. If the Windows App tour appears, select **Skip**.

1. Select **Devices** and verify that **SessionDesktop** appears.

   > **Note**: This is expected, because the Microsoft Entra user account you selected was assigned in the first lab *Deploy host pools and session hosts by using the Azure portal (Entra ID)* to the auto-generated **az140-21-hp1-DAG** desktop application group.

1. On the **SessionDesktop** card, select the ellipsis (`...`), and then select **Settings**.
1. In the **SessionDesktop** pane, turn off the **Use default settings** switch.
1. In the **Display settings** section, in the drop-down menu, select the entry **Select displays** and choose the displays you want to use for the session.
1. In the **SessionDesktop** pane, review the remaining options, including **Maximize to current displays**, **Single display when in windowed mode** and **Fit session to window**, without making any changes. 
1. Close the **SessionDesktop** pane. 
1. On the **SessionDesktop** card, select **Connect**.
1. When prompted for session credentials, use the same `User1` Entra ID account that you used to sign in to Windows App.

   > **Note**: Azure Virtual Desktop doesn't support signing in to Microsoft Entra ID with one user account, then signing in to Windows with a separate user account. Signing in with two different accounts at the same time can lead to users reconnecting to the wrong session host, incorrect or missing information in the Azure portal, and error messages appearing while using app attach or MSIX app attach.

   > **Note**: You will be automatically presented with the **SessionDesktop** window.

1. In the Remote Desktop session window, verify that you have full administrative access within the session (for example, select the **Windows** logo icon in the taskbar and then select the **Windows PowerShell(Admin)** item from the pop-up menu.
1. Within the Remote Desktop session window, select the Windows logo icon in the taskbar, select the avatar icon representing the Microsoft Entra user account you used to sign in and, in the pop-up menu, select **Sign out**.

   > **Note**: This will automatically terminate the Remote Desktop session. 

1. Back in **Windows App**, select the account profile picture in the top-right corner, and then select **Sign out**.
1. Select **Sign in** and sign in with the `User2` Entra ID credentials listed on the **Resources** tab in the lab interface. If prompted to add the account to Windows, choose the option to sign in to this app only.

   > **Note**: Select the user account which is the member of the Entra group with the **AVD-RemoteApp** prefix.

1. Select **Apps** and verify that **Command Prompt**, **Microsoft Word**, **Microsoft Excel**, and **Microsoft PowerPoint** appear.

   > **Note**: This is expected, because the Microsoft Entra user account you selected was assigned in the first lab *Deploy host pools and session hosts by using the Azure portal (Entra ID)* to the **az140-21-hp1-Office365-RAG** and **az140-21-hp1-Utilities-RAG** application groups.

1. Select **Command Prompt** to connect.
1. When prompted for session credentials, use the same `User2` Entra ID account that you used to sign in to Windows App.
1. Verify that a **Command Prompt** window appears shortly afterwards. 
1. In the Command Prompt window, type **hostname** and press the **Enter** key to display the name of the computer on which the Command Prompt is running.

   > **Note**: Verify that the displayed name starts with the **sh-** prefix.

1. At the Command Prompt, type **logoff** and press the **Enter** key to log off from the current Remote App session.
1. In **Windows App**, select the remaining apps to open Microsoft Word, Microsoft Excel, and Microsoft PowerPoint.
1. Close each session window.
