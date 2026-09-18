# Sys3xxDMCon and AMDT OctoPlant

Sys3xxDMCon can be used in combination with [AMDT OctoPlant](https://amdt.com/) to implement a highly sophisticated tightening data management system. It provides seamless backup and change tracking for Rexroth tightening systems (CS351, KE350).

Note that there is now also official documentation from [AMDT](https://amdt.com) in the [myAMDT Octoplant INFO - Supported Devices - Bosch Rexroth Tightening System 350](https://my.amdt.com/kb/octoplant-info/octoplant-info/device-and-software-support/supported-devices-extended-support/bosch-rexroth-system-3xxx#/). Accessing this needs a registration, but a guest account will work.

## Overview



## Step by step OctoPlant configuration instructions

Note, that some configuration must be done by using the AdminClient, some must be done using the UserClient. The following sections provide a step by step guide to correctly configure the system by detailing the steps needed. 

Please follow exactly and switch between AdminClient and UserClient accordingly!

### [Step 1] AdminClient - configure component

Using the default OctoPlant installation, the component used for managing the Bosch Rexroth tightening systems can be found under `Bosch Rexroth --> Schraubsystem (System 3xx)`. 

To open the component configuration, start the AdminClient and select `component type editor` from the mainview:

![alt text](resources/01-admin-component-editor.png)

The default settings must be changed to exclude the `*.chl` (channel image backup) and `ke.cel` (KE image backup) files for comparison. See the following about how this is supposed to look, if it is correctly configured:

![alt text](resources/02-admin-component-config.png)

Now close the AdminClient and configure a job on the client side.

### [Step 2] UserClient - create backup environment and add devices

To create a backup environment, the UserClient is needed - OctoPlant requires you to first create some environment on the client side, before you can configure it (on the server sider). You also use this to add you physical devices (called "components" in OctoPlant) to be included in data management.

To do so, open the UserClient and create a new folder for the new components - here is a sample for `Sample\Lab1`: 

![alt text](resources/03-user-create-component.png)

Then click the "new component" and add the `Schraubsystem (System 3xx)` to the newly created folder:

![alt text](resources/04-user-add-component.png)

!!! note

    Repeat adding new components for each KE350 or CS351! 

If you have added all components (KE350 and CS351), then only one step is left: to be able to configure the actual backup jobs on the server side, a base version needs to be checked in. To do so, click the `check in without base version`:

![alt text](resources/05-user-checkin-base.png)

### [Step 3] AdminClient - create backup jobs

Now that the client has checked in one or more components component, you can create backup jobs for it - as this is a admin/server side tasks, tha AdminClient is needed again.

!!! note

    The job must be configured for each component individually, so repeat the steps shown for each component you've added on the client side!

To do so, start the AdminClient and click `Jobs` to open the job editor:

![alt text](resources/06-admin-job-editor.png)

Then navigate to the newly created folder/component and click the 'Create' button to create a new backup job:

![alt text](resources/07-admin-job-create.png)

Then edit the job parameters as follows:

![alt text](resources/08-admin-job-parameters.png)

Parameters are:

- Jobname: Name it so you can identify the device you want to back up (and eventually the purpose, if you plan to add multiple jobs for the same device)
- Device: IP address of the controller to back up (CS351 IP address or KE350 IP address)
- Location of the Sys3xxDMConService: set to 127.0.0.1 if the agent executing the task is running on the same server, where the Sys3xxDMCon backup service is running, else provide the IP address of the server hosting the Sys3xxDMConService. 
- Executable path: Full path to Sys3xxBackupClient.exe (from the perspective of the file system of the server running the OctoPlant backup agent). 

Optionally also define a schedule or other settings as needed.

Finally click the `save` button to save the settings of the newly created job. 

Now you can either test running the jobs from the AdminClient or continue configuring it from the UserClient (there seems to be no way to configure the comarison from the AdminClient, so the recommended way is to switch to the UserClient and continue from there).

### [Step 4] UserClient - create initial backup and configure comparison settings

To be able to finish the configuration of the compare tool, at least one local version is needed - else the compare configuration is not available. 

To create the initial backup, start the UserClient and start the newly created job by selecting it and clicking the `start job`button:

![alt text](resources/09-user-job-firststart.png)

After the job has completed, copy the backup into a local folder, so you can work with it. To do so, select the job result and click the `copy backup into folder` button - choose the `working folder` as the destination and (if asked) select clean and overwrite:

![alt text](resources/10-user-job-savelocal.png)

After you have saved a copy, you can now change the comparison settings as follows:

- Select the component in the left pane tree view
- Right click the component and select `component properties` from the context menu or hit `<alt><return>`:

![alt text](resources/11-user-component-properties.png)

This will then open the component properties dialog with the `Schraubsystem (System 350)` already selected. Click `compare configuration`, then select the `ASCII` tab which shows the ' Backup\Backup.crc` properties:

![alt text](resources/12-user-compare-properties.png)

Add the following line:

    PARAM_LAST_CHANGE=*

This will allow OctoPlant to include the file `Backup\Backup.crc` into the version comparison, but exclude the file creation timestamp (which is updated with each backup run, not with any backup change).

Click ok and accept saving the changed component configuration. Repeat for the other components and you are ready to use the components and jobs for data management.

### UserClient - Initial check-in

Usually you will want to check-in the initial backup created in the previous step as the initial version. To do so, open the UserClient and right-click the component in left pane tree view, then select `create a new version`:

After a new version is created, check it in as initial version by right-clicking the component in left pane tree view and selecting `check-in` from the context menu (or hit `<ctrl>i`):

![alt text](resources/13-user-check-in.png)

Then click `check-in and close` to send the version to the server.

## Daily operation

Please see the OctoPlant manual for details. The following only gives a quick reference for some common tasks, not the full feature set!

### Check for changes

To check for changes, run the job and check the job results. The server will automatically compare the job result with the latest server version and also with the latest backup.

Selecting the component in the tree view quickly shows the state:

![alt text](resources/14-user-compare-overview.png)

The right click context menu allows to open the comparison...

### Accept changes

Usually the process is as follows:

1. Run a job
2. Copy the backup to a local folder
3. Check the changes and create a new version
4. Check-in the changes to the server

If you decide to create a new version, right-click the component in left pane tree view, then select `create a new version`. If there are any changes, this will then show the comparison view. 

The `Backup\Backup.crc`gives a high-level information about which device has changes in their image backup file (CS351, KE or SE-channels):

![alt text](image-5.png)

You can also drill down furthe, e.g. show some more details in the text report by opening the `report.txt` comparison. In the following example, the program name of program #0 was changed:

![alt text](image-4.png)

After reviewing the changes, click `create version and check in` to accept the changes and check-in a new version on the server as a new baseline for monitoring changes and to save a current image backup.

## Notes

Please note, that runtime data from the controller is not saved, especially
- Tightening results
- Error list
- Logbook


