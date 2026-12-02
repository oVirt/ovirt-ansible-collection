oVirt Disaster Recovery
=========

The `disaster_recovery` role responsible to manage the disaster recovery scenarios in oVirt.

Role Variables
--------------

| Name                           | Default value                    |                                                                                                                                                                                                                                                                                                                   |
|--------------------------------|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| dr_ignore_error_clean          | `false`                          | Specify whether to ignore errors on clean engine setup.<br/>This is mainly being used to avoid failures when trying to move a storage domain to maintenance/detach it.                                                                                                                                            |
| dr_ignore_error_recover        | `true`                           | Specify whether to ignore errors on recover.                                                                                                                                                                                                                                                                      |
| dr_partial_import              | `true`                           | Specify whether to use the partial import flag on VM/Template register.<br/>If `true`, VMs and Templates will be registered without any missing disks, if `false` VMs/Templates will fail to be registered in case some of their disks will be missing from any of the storage domains.                           |
| dr_target_host                 | `secondary`                      | Specify the default target host to be used in the ansible play.<br/> This host indicates the target site which the recover process will be done.                                                                                                                                                                  |
| dr_source_map                  | `primary`                        | Specify the default source map to be used in the play.<br/> The source map indicates the key which is used to get the target value for each attribute which we want to register with the VM/Template.                                                                                                             |
| dr_reset_mac_pool              | `true`                           | If `true`, then once a VM will be registered, it will automatically reset the mac pool, if configured in the VM.                                                                                                                                                                                                  |
| dr_cleanup_retries_maintenance | `3`                              | Specify the number of retries of moving a storage domain to maintenance VM as part of a fail back scenario.                                                                                                                                                                                                       |
| dr_cleanup_delay_maintenance   | `120`                            | Specify the number of seconds between each retry as part of a fail back scenario.                                                                                                                                                                                                                                 |
| dr_clean_orphaned_vms          | `true`                           | Specify whether to remove any VMs which have no disks from the setup as part of cleanup.                                                                                                                                                                                                                          |
| dr_clean_orphaned_disks        | `true`                           | Specify whether to remove lun disks from the setup as part of engine setup.                                                                                                                                                                                                                                       |
| dr_running_vms		               | `/tmp/ovirt_dr_running_vm_list`	 | Specify the file path which is used to contain the data of the running VMs in the secondary setup before the failback process run on the primary setup after the secondary site cleanup was finished. Note that the `/tmp` folder is being used as default so the file will not be available after system reboot. |

Example Playbook
----------------

```yaml
---
- name: Setup oVirt environment
  hosts: localhost
  connection: local
  vars_files:
     - ovirt_passwords.yml
     - disaster_recovery_vars.yml
  roles:
    - disaster_recovery
  collections:
    - ovirt.ovirt
```

Generate var file mapping [demo](https://youtu.be/s1-Hq_Mk1w8)
<br/>
Fail over scenario [demo](https://youtu.be/mEOgH-Tk09c)

Planned failover
----------------
The `fail_over` tag assumes that the source setup is lost, so it only recovers the storage domains, templates and VMs on the target setup.<br/>
For a planned failover, where the source setup is still healthy (site maintenance, a DR drill, or a storage array
which makes the source LUNs read-only once the replication is switched), use the `planned_fail_over` tag instead.
It runs the following steps:

1. Save the list of VMs which are running on the source setup (`dr_source_map`) in the `dr_running_vms` file.
2. Shut down the VMs, update the OVF_STORE disks and remove the mapped storage domains from the source setup. The data on the storage is kept.
3. Pause, so that the storage replication can be switched to the target setup. Press ENTER once the target storage domains are ready to be used.
4. Import the storage domains and register the templates and VMs on the target setup (`dr_target_host`).
5. Start the VMs which were running on the source setup.

```console
$ ansible-playbook dr_play.yml --tags planned_fail_over
```

With the default values of `dr_source_map` and `dr_target_host` this fails over from the primary setup to the secondary setup.
If the target setup still has the mapped storage domains from an earlier run, clean it first, as the fail-back operation does:
`ansible-playbook dr_play.yml --tags clean_engine -e dr_source_map=secondary`.
To return to the primary setup, use the fail-back operation.<br/>
The playbook has to be run from an interactive terminal because of the pause, and the `ovirt-dr` script has no action for a planned failover.

Scripts
-------
The ovirt-dr script should provide the user a more convenient way to run
disaster recovery actions as a way to avoid using ansible playbooks directly.
There are four actions which the user can execute:
- `generate`	Generate the mapping var file based on the primary and secondary setup, to be used for failover and failback
- `validate`	Validate the var file mapping which is used for failover and failback
- `failover`	Start a failover process to the target setup
- `failback`	Start a failback process from the target setup to the source setup

Each of those actions are using a configuration file whose default location is `disaster_recovery/files/dr.conf`<br/>
The configuration file's location can be changed using `--conf-file` flag in the `ovirt-dr` script.<br/>
Log file and log level can be configured as well through the `ovirt-dr` script using the flags `--log-file` and `--log-level`


Example Script
--------------
For mapping file generation (from the `./roles/disaster_recovery/files/` directory):
```console
$ ./ovirt-dr generate --log-file=ovirt-dr.log --log-level=DEBUG
```
For mapping file validation:
```console
$ ./ovirt-dr validate
```
For fail-over operation:
```console
$ ./ovirt-dr failover
```
For fail-back operation:
```console
$ ./ovirt-dr failback
```
