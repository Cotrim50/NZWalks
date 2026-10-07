# TwinSAFE

## Overview

This document describes how to implement the TwinSAFE projects that are already defined, namely:
- Standard EOLT
- EOLT with light barriers
- Flex lines

In a later chapter, it is also described how to set up a TwinSAFE project from scratch.


## Requirements
- TwinCAT  3.1.4020.0. or later.
- TwinCAT 3 Safety Editor 1.4.13 or later. (can be downloaded by creating an account [here](https://www.beckhoff.com/en-en/products/automation/twinsafe/twinsafe-software/te9000.html))

## Beckhoff Documentation
- L:\CE - Industrialization\02 Departments\30442 - Software\_Formação Documentação\TwinSafe
- [Youtube Tutorial](https://www.youtube.com/watch?v=Jax7uCAiP7g&list=PLVsExshkxYmkbW199uBB_g2IpraWhmIz-&index=1)
- [TE9000 & TwinSAFE Wiki](https://automacaoweb.wordpress.com/2025/06/11/twinsafe-twincat-3/)

## Mechanical Installation
Before adding the I/Os terminals to the rail, it is necessary to set the TwinSAFE address using the 10-way DIP switch [1] on the left-hand side of a TwinSAFE terminal. TwinSAFE addresses from 1 to 1023 are available.

> ⚠️ **MANDATORY**
>  
>The following addresses must be respected:
> - 1st EL1918 - FSoE Address = 1
> - 1st EL2904 - FSoE Address = 2
> - 2nd EL1918 - FSoE Address = 3
> - 2nd EL1918 - FSoE Address = 4

> ⚠️ **Warning**
>  
> Each TwinSAFE address may only be used once within a network or configuration.  
> Address `0` is not a valid TwinSAFE address


![TwinSAFE address DIP switch](images/dip_switch.drawio.png)


The more components are plugged behind the EK11xx EtherCAT Coupler or the EL9410 Power Supply
Terminal, the higher the E-bus current that the power supply units must provide. With increasing current the
waste heat from the power supply units also increases.
The following notes show thermally good and thermally bad arrangements of the TwinSAFE components.

### Thermally Good
![Thermally good](images/thermally_good.png)
### Thermally Poor
![Thermally poor](images/thermally_poor.png)


## TwinSAFE Project Deployment & Integration

TwinSAFE deployment starts from the standard PLC TwinCAT project template. 
Once the PLC project is created, all I/O terminals must be scanned and verified in the TwinCAT System Manager before proceeding with the TwinSAFE project import and configuration.

> ⚠️ **MANDATORY**
>  
> Make sure that the following addresses are being respected:
> - 1st EL1918 - FSoE Address = 1
> - 1st EL2904 - FSoE Address = 2
> - 2nd EL1918 - FSoE Address = 3
> - 2nd EL1918 - FSoE Address = 4
>
>Otherwise the I/O automatic linking wil not work. For more information on how to change the adresses, go to [this](#mechanical-installation) chapter.

There is a tutorial video available (L:\CE - Industrialization\02 Departments\30442 - Software\_Formação Documentação\TwinSafe) or follow the steps below.

With that, right-click on _SAFETY_ and select _Add Existing Item..._

![import twinsafe](images/import_twinsafe.png)

Go to the AzureDevOps > PREHPT_INDUSTRIALIZATION > TwinSAFE.

There are 4 TwinSAFE projects available [TwinSAFE Standard Projects](#twinsafe-standard-projects):

- Standard EOLT → PrehTwinSAFE
- EOLT with light barriers → PrehTwinSAFE_LB
- Flex lines → PrehTwinSAFE_Flex
- Flex lines with laser → PrehTwinSAFE_Flex_Laser

Select the file _.tfzip_ that matches your application. In case, none of these matches your scenario, go down to chapter [How to add UserFBs from the PrehTwinSAFE library](#how-to-add-userfbs-from-the-prehtwinsafe-library) to learn how to use _UserFBs_ or to  chapter [TwinSAFE Project Development](#twinsafe-project-development) to create a TwinSAFE project from scratch.

![import twinsafe2](images/import_twinsafe2.png)

<!-- The following message will show. Click _yes_ to take over existing links.

![import twinsafe3](images/import_twinsafe3.png) -->

If the library _PrehTwinSAFE_ is missing, you will need to install it manually by accessing to _Safety Library Repository_. You can change where you search the location of the file.

![library1](images/library.png)

![library2](images/library2.png)

If the library is already installed, click on _Verify Complete Safety Project_ to check if any errors show.

![verify safety](images/verify_safety.png)

One of the errors that will show is the one presented in the figure. This is related with the  software version of the EL1918, in which the safety logic will be download.

![software version2](images/software_version2.png)

Click on _Target System_. As shown in the figure below, the software version is unavailable. Therefore, it is necessary to link the EL1918 from the template to the EL1918 physically installed in the PLC. This is done by clicking the button to the right of _Physical Device_.

![software version](images/software_version.png)

Select the first EL1918 terminal.

![select el1918](images/select_el1918.png)

Now the software version and the serial number will show in the target system properties.

![select el1918_2](images/select_el1918_2.png)

The project should have no errors now.

![no errors](images/no_errors.png)


Next, we will start downloading the safety program to the EL1918 terminal. Click on _TwinSAFE > Multi-Download Safety Project(s)_ command and follow the next steps. The username is _Administrator_ and the password is _TwinSAFE_.

![download1](images/download1.png)
![download2](images/download2.png)
![download3](images/download3.png)
![download4](images/download4.png)


After these steps, click on _Hashes.shv_.

![hash10](images/hash10.png)

The window will show all the hashes related with the _TwinSAFE_ project. Click on the _Refresh_ (Double green arrow) button and then click on the last button on the right to save the file. This file will make sure that no properties were changed on the safety project.

![hash20](images/hash20.png)

Save the file with the name _hash_machine_ inside the safety project folder.

![hash30](images/hash30.png)

Go back to the _GVL_ and force bRunStop to TRUE and the group state will change to RUN. In case you want to see the safety variables, you can open the _Variable Mapping_ by going to _View > Other Windows > Variable Mapping_.

![bRunStop](images/bRunStop.png)

With this, the TwinSAFE project is successfully implemented in your PLC project.

![RUN2](images/RUN2.png)

## TwinSAFE Standard Projects


This chapter describes the structure and content of the standard TwinSAFE projects used within Preh.

Four standard TwinSAFE project configurations are currently available:
- Standard EOLT → PrehTwinSAFE
- EOLT with light barriers → PrehTwinSAFE_LB
- Flex lines → PrehTwinSAFE_Flex
- Flex lines with laser → PrehTwinSAFE_Flex_Laser

Each project includes a predefined safety architecture, a set of _User Function Blocks_, and a structured organization of safety groups.

The purpose of these standard projects is to ensure consistency, reduce engineering time, and guarantee compliance with the defined safety concept.

This chapter provides an overview of the elements included in each project, describes the role of the implemented User Function Blocks, and explains how to extend the project by adding new safety groups when required.


### PrehTwinSAFE

The PrehTwinSAFE uses the following I/O electrical scheme.

![IO_scheme](images/IO-prehtwinsafe.png)

The project includes the following Safety Groups.

![twinsafe_groups](images/prehtwinsafe_groups.png)


### PrehTwinSAFE_LB

The PrehTwinSAFE_LB uses the following I/O electrical scheme.

![IO_scheme](images/prehtwinsafe_lb.png)

The project includes the following Safety Groups.

![IO_scheme](images/prehtwinsafe_lb_groups.png)


### PrehTwinSAFE_Flex

The PrehTwinSAFE_Flex uses the following I/O electrical scheme.

![IO_scheme](images/prehtwinsafe_flex.png)

The project includes the following Safety Groups.

![IO_scheme](images/prehtwinsafe_flex_groups.png)

### PrehTwinSAFE_Flex_Laser

The PrehTwinSAFE_Flex_Laser uses the following I/O electrical scheme.

![IO_scheme](images/prehtwinsafe_flex_laser.png)

The project includes the following Safety Groups.

![IO_scheme](images/prehtwinsafe_flex_laser_groups.png)

As it can be seen, this project uses 3 Input terminals EL 1918. The FSoE Adress of this terminal should be 5. For more information on how to change the adresses, go to [this](#mechanical-installation) chapter.

Due to the unavailability of terminals at the time this documentation was created, input 1 of the third EL1918 terminal was temporarily mapped to input 8 of the second EL1918 terminal.
However, this mapping must be corrected in the _GVL1.sgvl_ tab.
After completing this additional step, the standard procedure should be followed, namely proceeding with the remaining steps and uploading the safety logic to the _Target System_.

## User Function Blocks

There are a couple of _UserFBs_ already created in the PrehTwinSAFE library. A brief description will be presetend below:

- **Door_Flex**: Used for laser doors. Enables or disables the laser based on the door status.
- **EmergencySTOP**: Function block designed for the emergency stop button, including reset functionality.
- **EmergencySTOP_Flex**: Handles the emergency stop for the entire line, connecting all machines in the system.
- **Guards**: Ensures that both maintenance doors are closed before allowing the machine to start.
- **Guards_Flex**: Ensures that both maintenance doors are closed before allowing the machines in the line to start.
- **LightBarriers_Flex**: Monitors the status of one light barrier (additional function blocks can be added for multiple barriers).
- **MainAir**: Enables or disables the main electrovalve of the pneumatic circuit.
- **MainAir_Flex**: Enables or disables the main electrovalve of the pneumatic circuit based on the overall line status.
- **Motor_Flex**: Enables or disables the conveyor motor.
- **OperatorDoor**: Controls the opening and closing of the operator door (prepared for integration of safety edge/rubber if required).
- **PlateController**: Enables or disables the EOLT rotary plate depending on the safety status.
- **PlateControllerBarriers**: Enables or disables the EOLT rotary plate based on the status of the light barriers. It also controls the _Safe Torque Off (STO)_ of the EF3 rotary indexing table controller.  
  STO removes the motor torque, allowing the plate to stop with reduced brake effort, resulting in lower mechanical wear over time.
- **RemotePowerON_Flex**: Allows other machines in the line to remotely power on all machines, provided that no emergency stop condition is active.
- **Robotics_Flex**: Enables safe operation of the robots based on the status of guards and light barriers.
- **SafetyAir**: Enables or disables the safety electrovalve of the pneumatic circuit.
- **SafetyAir_Flex**: Enables or disables the safety electrovalve of the pneumatic circuit based on the overall line status.
- **SafetyCircuit**: Monitors whether all safety conditions are satisfied.
- **SafetyCircuit_Flex**: Monitors whether all safety conditions are satisfied for the entire line.
- **SafetyHV**: Enables or disables the high-voltage circuit based on the emergency stop and guard status.



## TwinSAFE Project Development

In TwinCAT create a new TwinCAT Project. Connect your PC to the CXxxxx using an Ethernet (RJ45) cable and configure the PC IP address within the same IP range as the CX controller.
Once the network connection is established, the existing hardware in the control system can be scanned.
The CXxxxx controller must be in _CONFIG MODE_ (TwinCAT system tray icon shown in blue) in order to perform the hardware scan. (see [Module PRIDE](https://pttrfis01/Documentation/PrehAcademy/02%20Preh%20Advanced%20Course/index.html) in case you have any doubts).

![Scan I/O](images/scan_devices.drawio.png)

The scan command will detect all hardware installed in the control system, including both TwinSAFE EL/KL safety terminals and standard EL/KL I/O terminals.

![Modules I/O](images/IO_Modules.drawio.png)

Now, a new project can be created via _Add New Item…_ in the context menu of the Safety node.

![Add New Item](images/addnewitem.png)

The second option should be selected, which will create 2 preconfigured _ErrAck_ and _Run_ mappings.

![safety project](images/safety_project.drawio.png)

The default options can be kept.

![safety project2](images/safety_project2.drawio.png)

Once the project has been created with the project wizard, the safety project can be assigned to the physical TwinSAFE terminal EL1918 by selecting the _Target System_ node.

![Target System](images/target_system.png)

Set the target system to EL1918 via the drop-down list and link it with the EL1918 terminal (the one that will have the safety logic) via the _Link Button_  next to _Physical Device_. Enable the four checkboxes as shown in the figure.

![Target System2](images/target_system2.drawio.png)

After adding the EL1918 controller, the serial number and the address set via the DIP switch (located on the left‑hand side of the terminal) must be verified.
The FSoE safety address (_Safe Address_) configured in the software must be synchronized with the hardware address of the EL1918 terminal.
To synchronize the FSoE hardware address with the address configured in the software, click the icon indicated by the green upward arrow next to the _Hardware Address_ field.

![Target System3](images/target_system3.drawio.png)

The communication between the safety logic and the I/O level is realized via an alias level. At this alias level (sub-node _Alias Devices_) corresponding alias devices are created for all safe inputs and outputs, and also for standard signal types. 
For the terminal that executes the safety logic itself (EL1918), the corresponding alias device must be created manually.

By default, a single TwinSAFE group is created. However, it is considered best practice to create separate safety groups for each safety function. For example, one group for emergency stop devices, another for safety light curtains, door monitoring, etc.

![Import safety logic terminal](images/import_safety_terminal.drawio.png)

The terminal that will execute the safety logic must be selected; in this case, the EL1918.
Although two variants of this terminal are available, the _FW 2_ version must be selected, as it is the only version that supports the EL1918 being used as the _Target System_.

![Import safety logic terminal](images/select_FW_2.drawio.png)

Double click on the Alias Device of EL1918 and change the _Linking Mode_ to _Local_. This is the only one that will need to do this procedure

![Linking Mode](images/linking_mode.drawio.png)

For the other safe inputs and outputs, this can be done automatically via importation from I/O configuration.

![Linking Mode](images/import_alias_device.png)

Select the safety terminals you intend to use. If more terminals are imported than required and remain unused, TwinCAT will generate an error. In that case, remove the unnecessary terminals.

![Linking Mode](images/import_alias_device2.drawio.png)

![import alias](images/import_alias.png)

After a successful import, the corresponding safety module alias can be viewed in the _Alias Devices_ folder.
One alias corresponds to the EL1918 terminal that executes the safety logic (and also acts as a safety input terminal), while the remaining correspond to TwinSAFE terminal used exclusively for safety-related outputs.

![Linking Mode](images/alias_devices.drawio.png)
## Creating the safety application
### Linking variables

In case there isn't a PLC project, it should be created one. In POU _Main_, the following variables should be created.

![Create Variables](images/create_variables.drawio.png)

Rebuild the solution.

![Rebuild](images/rebuild.drawio.png)

After a successful compilation with no errors, the instances created for the standard inputs and outputs can be verified in the _xxxxxxxxx Instance_ subfolder. Now, we need to link to the Alias that are already on the TwinSAFE group.

![Link Variables](images/link_variables.png)

Double click on the first Alias _ErrorAcknowledgement.sds. In the subfolder _Linking_, click on the button right to _Linked to:_ and select the variable initiated on the PLC project.

![Link error](images/link_error.png)

Do the same process for the other variables.

### Safety Logic (FBs)
The safety application is realized in the SAL worksheet pertaining to the TwinSAFE group (SAL - Safety Application Language).

As mentioned before, it is considered best practice to create separate safety groups for each safety function. For example, one group for emergency stop devices, another for safety light curtains, door monitoring, etc.

In this tutorial, a simple TwinSAFE logic is implemented to demonstrate how a standard PLC start push‑button can be safely combined with an emergency stop function.
A momentary Start push‑button (standard PLC input) and an Emergency Stop (safe input) are used to control the machine run signal (Machine_Run).
When the Start button is pressed while the Emergency Stop is in a safe state, the machine is latched in the RUN state.
If the Emergency Stop is activated, the machine stops immediately and the RUN state is reset.
To restart the machine, the Emergency Stop must be released, the safety reset performed, and the Start button pressed again.

The following diagram shows the electrical wiring of the safety input and output terminals used in this example, and therefore determines the safety variables that will be created and used in the TwinSAFE logic.
The Start button will be wired to a normal terminal on the PLC, to showcase how it is possible to use standard inputs in the safety project.

![IO](images/IO.png)

Start by creating the following variables on the safety project.

![Safety GVL](images/safety_gvl.png)

![Safety GVL2](images/safety_gvl2.drawio.png)

In the same menu, start by linking the safety variables with the physical IOs by clicking in the _..._ button. First the inputs.

![Inputs](images/inputs_IO.png)

And the outputs.

![Outputs](images/outputs_IO.png)

The following function blocks will be used. Open the toolbox and drag them to the _network_ space (_View > Toolbox_).

![fb](images/fbs.png)

Make the wiring as seen in the figure by double clicking on the white boxes of the inputs and outputs of each block.

![fb_logic](images/fb_logic.png)

To apply redundancy on both contacts of the emergency button, change the _Channel interface_ to _Two-Channel_.

![estop_properties](images/estop_properties.png)

Change the Reset contact of the _safeRS_ block to _NO_.

![reset_properties](images/reset_properties.png)

As seen above, we're missing the start button in the _safeAnd_ block, since this one needs to be created on the PLC project.

> ⚠️ **Standard inputs in the safety project**
>  
> The AndIn1 input differs from the AndIn2-AndIn8 inputs in such a way that it can also be linked with a standard input. This makes it possible to switch off a safe output using a standard signal. SafeAnd block is the only that can have standard inputs. 

Start by creating the variable on the PLC project and do _Rebuild Project_ again.

![gvl](images/gvl.png)

Create a new Alias Device for this input by right clicking on _Alias Device > Add > New Item..._

![startbutton](images/startbutton.png)

Link the standard variable with the new _Alias Device_.

![startbutton2](images/startbutton2.png)

Create a new global variable for Start Button and link with its _Alias Device_.

![startbutton3](images/variable_startbutton.png)

It will now be possible to use _StartButton_ as an input for the _safeAnd_ block.

![startbutton4](images/startbutton4.png)

The project is now setup. Next, in the top command bar of the TwinCAT editor, select the _TwinSAFE_ menu.
Choose the _Verify Safety Project_ command to check whether the safety program is correctly configured and properly interconnected.
The _Verify Complete Safety Project_ command allows the verification of the entire safety project, including both software and hardware components.

![verify_project](images/verify_project.png)

If no errors are displayed on the _Error List View_, we can proceed to download the program to the PLC. However, in case you have a warning simillar to the one below, it is not mandatory, but is advisable to change the order of execution of the FBs.

![order_execution](images/order_execution.png)

Just double click on the block, select _Order Of Exectuion_ and drag the FB to the position you want.

![order_execution2](images/order_execution2.png)

Next, we will start downloading the safety program to the EL1918 terminal. Click the _Multi-Download Safety Project(s)_ command and follow the next steps. The username is _Administrator_ and the password is _TwinSAFE_.

![multi_download](images/multi_download.png)
![multi_download2](images/multi_download2.png)
![multi_download3](images/multi_download3.png)
![multi_download4](images/multi_download4.png)
![multi_download5](images/multi_download5.png)
![multi_download6](images/multi_download6.png)


Log in to the PLC and click on _Show Online Data_ (glasses icon or _TwinSAFE > Show Online Data_).

![login_PLC](images/loginPLC.png)

The _TwinSafeGroup_ will display the following message, since the Alias Device _Run.sds_ that controls this Safety Group is not active.

![stop_msg](images/stopmsg.png)

Go back to the _MAIN_ and force _bRunStop_ to _TRUE_ and the group state will change to _RUN_. In case you want to see the safety variables, you can open the _Variable Mapping_ by going to _View > Other Windows > Variable Mapping_.

![true](images/true.png)

![run](images/run.png)

It is possible to run simulations without any hardware connected to the PLC by clicking _Debug Safety Project_ and then _Start Debugging_. To change the state to _RUN_, double-click the online value of _RunStop_.

As can be seen, the _safeAnd_ and _safeRs_ FBs are in run mode (yellow flag in the bottom-left corner), while the _safeEstop_ FB is in stop mode. This is because the _bResetEmergency_ signal must be set to _TRUE_ and then back to _FALSE_ to restart the system. By clicking both _bEmergencyCH1_ and _bEmergencyCH2_ (to simulate the NC contacts of the emergency stop button) and by double-clicking the online value of _bResetEmergency_, all FBs enter run mode.

If the _StartButton_ is forced to _TRUE_, the _MACHINE_RUN_ signal is set to _TRUE_, as expected.

![machine_run](images/machine_run.png)

If, for any reason, the emergency button is pressed, the machine stops. Even if the _StartButton_ is pressed again, the machine will not restart because the emergency button must be restarted first.

![emergency set](images/emergency.png)



## How to add UserFBs from the PrehTwinSAFE library

First make sure you have the library installed and added on your references. Then click on the safety group where you want to add a new _UserFB_. In this example, we will go to the safety group _LightBarriers_ and double-click on _LightBarriers.sal_.

![add userfb](images/add_userfb1.png)

Right-click on the white space, go to _User FB Handling > Add_.

![add userfb2](images/add_userfb2.png)

Select the _User FB_ that you pretend to implement and click _OK_.

![add userfb3](images/add_userfb3.png)

You will now have 2 _User FBs_ in the same safety group. 

![add userfb4](images/add_userfb4.png)

Now you will need to connect the I/Os and mapping them in the _GVL1.sgvl_. Don't forget to link both _Assignment_ and _Usages_ in order to not have any errors.

![add userfb5](images/add_userfb5.png)

After this you should verify the safety project. For that go to _TwinSAFE > Verify Complete Safety Project_.

![verify safety](images/verify_safety.png)


If no errors are detected, you can proceed to save your new TwinSAFE project by following the steps below.

Select the desired location and define an appropriate name for the TwinSAFE project. This project can later be reused and deployed in other machines.

As a new type of TwinSAFE project has been created, it is necessary to generate a hash file and store it in the database. This ensures that, when the machine starts, the TwinSAFE project is properly validated.

To generate and save the hash file, click on _Hashes.shv_.


![hash10](images/hash10.png)

The window will show all the hashes related with the _TwinSAFE_ project. Click on the _Refresh_ (Double green arrow) button and then click on the last button on the right to save the file. This file will make sure that no properties were changed on the safety project.

![hash20](images/hash20.png)

Save the file and later add to the database where the machines will be running, in order to create a standard.

![hash30](images/hash30.png)

Ok now the only thing left is to upload the safety logic to the _Target System_. Click the _Multi-Download Safety Project(s)_ command and follow the next steps. The username is _Administrator_ and the password is _TwinSAFE_.

![multi_download](images/multi_download.png)
![multi_download2](images/multi_download2.png)
![multi_download3](images/multi_download3.png)
![multi_download4](images/multi_download4.png)
![multi_download5](images/multi_download5.png)
![multi_download6](images/multi_download6.png)


Log in to the PLC and click on _Show Online Data_ (glasses icon or _TwinSAFE > Show Online Data_).

![login_PLC](images/loginPLC.png)

The _TwinSafeGroup_ will display the following message, since the Alias Device _Run.sds_ that controls this Safety Group is not active.

![stop_msg](images/stopmsg.png)

Go back to the _GVL_ and force _RunStop_ to _TRUE_ and the group state will change to _RUN_. In case you want to see the safety variables, you can open the _Variable Mapping_ by going to _View > Other Windows > Variable Mapping_.

![true](images/true.png)

![run](images/run.png)