
# Dashboard

Shows the title of the job, the status, the customer, and device name.

## Statuses

1. Starting: Locating data
2. Initializing: Data being built
3. Running: Active, recovery data is accessible
4. Paused: Job is running, but not accessible
5. Stopped: A manual action, not active or accessible, delete-able in this state.

### Issues

1."Loadlibrary failed with error 87", this is usually due to OpenGL driver issues. Can be resolved by editing  C:\ProgramData\RecoveryCenter\config.json with:

```json
{

   "use_software_opengl": true

}
```

### Restoration Tools

1. Direct Restore: Granular recover utility for MSQL and Exchange DB's. You can open and browse Exchange/SQL DB's and select individual objects, tables, folders, or emails.
2. Bare Metal Restore: A protected system image is written back to a new hardware system from an offline recovery utility.
3. Analysis Tool: Gathers troubleshooting, diagnostic, configuration, and log data from the running system.
4. Live Mode: A production recovery operation tool.
