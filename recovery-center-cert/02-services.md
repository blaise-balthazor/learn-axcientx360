
# Recovery Center Components

Two background services and a frontend UI application are installed on the target system. These communicate with the vault and perform authentication, browsing of systems and metadata, and retrieving data.

## xCloud Recovery Center Service

Runs in the background on the system to manage recovery jobs. It is responsible for creating, managing, and deleting recovery jobs. This service is persistent through reboots and shutdowns.

## xCloud Virtual Disk Service

Cloud metadata is used to defined the physical disk volumes. Data is then retrieved from the local cache repository if available. If not available, it will traverse the WAN from the vault.

The machine is then presented with virtual block storage devices matching the recovery point. These can then be mounted to the machine as a new drive letter or sub-folder within a folder.

## Disaster Recovery Access Layer (DRAL)

A service running on the vault. It provides secure data transport, authentication, and metadata retrieval.

Recovery Center connects to DRAL in order to authenticate and browse protected systems and recovery points on the vault. 

This is available on Axcient-hosted vaults and self-hosted private vaults, as well as appliance systems and D2C systems.
