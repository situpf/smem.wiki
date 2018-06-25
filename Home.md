Introduction
SMEM is a tool originally based in the tool QMEM that was writed to work with SunGrid Engine. SMEM has been an adaption of the QMEM to Slurm.

SMEM report us the current state of the resources available in a Slurm cluster with the possibility to choose if we want to view the jobs that are allocating the resources.

SMEM monitors the current state of the resources available in a Slurm cluster with the possibility to choose which jobs we want to list (we can indicate to the tool that we want to see only the jobs that belong to some user, partition or computers).

Requisites
To be able to run SMEM in our cluster, this tool needs to be executed in a computer that belongs to the Slurm cluster. The tool needs to have access to the slurm commands sacctmgr, scontrol, sstat, sinfo and sacct.

As this tool is a php script, we also need to have php interpreter installed in the computer.

Installation
The only modification that is necesary to be done in the computer i to add this line in the sudo file:

ALL ALL=(ALL) NOPASSWD: /usr/bin/sstat

By default, the sstat command only allow us to show information of our jobs. We need to modify this behavior to be able to run stat to collect some information of all the jobs that are in the cluster. This is done by SMEM using the sudo tool, so it is needed to add the previous line in the sudo file.

It is also advisable to have SMEM available in the PATH.

How to use it
Usage:

`smem	[[-u] [<user-list>]] [-p <partition-name>] [-w <host-list>] [[-g] [<resources-list>]]`

`-u [<user-list>]` Shows the resources in use by all the jobs currently running. If the user list is present, shows only the running jobs that belong to the users list. The resource list has to be comma separated list.

Example 1:
![](https://www.upf.edu/documents/1611240/213291071/u.png)

Example 2:
![](https://www.upf.edu/documents/1611240/213291071/-ulist.png/bfa68d81-d266-0087-ba2a-402f95da38fa?t=1527059460440)

`-p <partition-list>` Shows information only for the given partitions The partitions has to be. a comma separated list.
![](https://www.upf.edu/documents/1611240/213291071/Captura+de+pantalla+de+2018-05-22+12-12-04.png/d5a775bf-8e7a-4dd7-cbee-a6107056ae24?t=1527059612285)
`-g [<resource-list>]` Show the usage of the general resources. If the resource list is present, shows only the usage of the resources that are in the list. The resource list has to be comma separated list.
![](https://www.upf.edu/documents/1611240/213291071/Captura+de+pantalla+de+2018-05-22+12-13-42.png/be127948-c45d-4dc8-2339-1fecdcd32075?t=1527059577100)
`-w <host-list>` Show information only for the given host list. The host list has to be a comma separated list.
![](https://www.upf.edu/documents/1611240/213291071/Captura+de+pantalla+de+2018-05-23+08-08-38.png/b0ee2e48-9029-d403-a542-b0c4df1f4353?t=1527059512355)
`-h` Shows this help.
![](https://www.upf.edu/documents/1611240/213291071/Captura+de+pantalla+de+2018-05-23+08-00-58.png/7c39e135-cf38-b662-858f-4a8776b58245?t=1527059551302)

