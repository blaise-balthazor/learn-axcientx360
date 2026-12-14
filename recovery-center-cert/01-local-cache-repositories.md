
# Purpose

While reading the overview, this was mentioned a few times. Although I understand the basis of what they are mentioning, I would like to understand what is happening in the background. 

## D2C (Direct 2 Cloud) 
This is sending backups straight to the cloud without local hardware or connecting a network directly to the provider using a WAN.

This means backup data goes straight from laptops, servers, or virtual machines to the cloud storage pool. This removes the need for an onsite device as previously stated.

This is especially useful when a company has remote workers, cloud-based storage (like sharepoint), or simply keeping a hardware free copy for disaster recovery.

# What is local cache?

The main component of axcient's no hardware for business continuity and disaster recovery (BCDR).

This is an encrypted, compressed, database containing block storage for your umbrella systems.

This greatly improves recovery speed as systems do not need to download bulky data from the cloud.

## Requirements / Limitations

Minimum OS requirements 
1. Windows Server 2008 R2
2. Windows 8
3. Any supported linux OS.

### Storage

Data for local cache can be stored on a locally-attached storage device such as a USB or a network share.

### Compute requirements 

1. Local cache requires 1GB of RAM per 4TB of local cache storage used.
2. For 32-bit systems, the maximum side is 12TB (Maximum for Windows w/ a 32-bit process)
3. To support these instructions, your CPU must be an Intel Broadwell design or newer, or the AMD equivalent, circa 2011.

These limitations apply to the total size of the local cache including all systems that are sharing the cache.

#### Local cache size considerations

To reach 12TB, the protected system running the agent must have 3GB of RA free for JUST the local cache index + some for agent operations.

# Recovering with a local cache
![LOCAL CACHE IS NOT AN INDEPENDENT LOCAL BACKUP]

## Local machine recovery
1. Restore directly from the protected machine (as long as local cache is enabled) using axcients "Bare Metal Restore tools ISO".
2. Restore via a Virtual Disk Image export on your machine.

An internet is required to do so for authentication, identification, and meta data or other information recovery.

# Local cache reporting

Scan results are sent to the backup server. The results of the local cache verification is displayed in the "Protected Systems" page under the "Status" column. Additiona; details are available.

## Reporting Icons

1. Green: Indicates that the local cache test passed.
2. Yellow: Indicates that local cache test passed but not within 48-72 hours longer than the scheduled interval.
3. Red: Indicates the most recent test failed. Missing blocks are pushed into the cache on the next backup. This should change the status from red to green if successful.
4. Gray: Local cache not enabled for that system or local cache testing has not been performed.

5. ![Local cache for D2C endpoints are expected to have local cache enabled]

### Troubleshooting failed verification 

Use the "aristos.log" file in the agent installation directory on the protected system. Look for errors messages associated with the local cache.
Use the "local_cache_verification.log" for Errors, status, and scheduling.

![Verification will be skipped during business hours]
#### Common issues

1. Gray icon: ensure local cache is enabled for D2C (must wait 24hrs after for icon change). Agent version on endpoint needs to be 2.31.877 or higher.
2. Red icon: ensure local cache storage device is accessible or out of space.
3. Multiple open superblocks: If a local cache runs out of space during a backup, the agent may be unable to close a full superblock. This will cause multiple super blocks to be opened giving errors in the agent logs. Delete the contents of the local cache repository folder, local_cache_verification.json, then perform a new incremental backup of the system.
