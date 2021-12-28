**Windows 10 STIG Role Variables**

Summary
-------
As the end user you should only need to adjust the variables found within the defaults/main.yml. These address things ranging from very high level role controls to site specific host settings. Please review these before running the role to get a full understanding of what will need to be configured before running this role. 

Global Variables
-------

### Disables whole control sections
#### High Risk Fixes
`win10stig_cat1_patch: true`
#### Medium Risk Fixes
`win10stig_cat2_patch: true`
#### Low Risk Fixes
`win10stig_cat3_patch: true`

#### The minimum ansible version required to run this role
`win10stig_min_ansible_version: "2.6"`

#### We've defined complexity-high to mean that we cannot automatically remediate the rule in question.  In the future this might mean that the remediation may fail in some cases.
`win10stig_complexity_high: false`

#### We've defined disruption-high to indicate items that are likely to cause disruption in a normal workflow.  These items can be remediated automatically but are disabled by default to avoid disruption.
`win10stig_disruption_high: false`

#### This parameter disables controls that could have a very lengthy find. For example removing all files of a specific file type that search the entire drive. If there is an action tied to the lengthy search the action task will be disabled as well
`win10stig_lengthy_search: true`

#### Var used when testing with Travis based pipelines
`winstig_skip_for_travis: false`

#### Some tasks need to be skipped for CI/CD testing to work correctly
`winstig_skip_for_test: false`

`win10stig_workaround_for_disa_benchmark: true`
`win10stig_workaround_for_ssg_benchmark: true`

#### tweak role to run in a non-privileged container
`win10stig_system_is_container: false`

#### tweak role to run skip tasks irrelevant for virtualized computers
`win10stig_system_is_vm: true`

#### This will skip the echo true tasks related to not implemented controls
`win10stig_run_notimplemented: false`

**These variables correspond with the STIG IDs defined in the STIG and allows you to enable/disable specific rules.<br>PLEASE NOTE: These work in coordination with the cat1, cat2, cat3 group variables. You must enable an entire group in order for the variables below to take effect.**
#### CAT 1 Rules
````
wn10_00_000040: true
wn10_00_000045: true
wn10_00_000050: true
wn10_00_000070: true
wn10_00_000100: true
wn10_00_000145: true
wn10_00_000150: true
wn10_00_000240: true
wn10_AC_000045: true
wn10_CC_000075: true
wn10_CC_000155: true
wn10_CC_000180: true
wn10_CC_000185: true
wn10_CC_000190: true
wn10_CC_000315: true
wn10_CC_000330: true
wn10_CC_000345: true
wn10_SO_000140: true
wn10_SO_000145: true
wn10_SO_000150: true
wn10_SO_000165: true
wn10_SO_000195: true
wn10_SO_000205: true
wn10_UR_000015: true
wn10_UR_000045: true
wn10_UR_000065: true
````
#### CAT 2 Rules
````
wn10_00_000005: true
wn10_00_000010: true
wn10_00_000015: true
wn10_00_000025: true
wn10_00_000030: true
wn10_00_000031: true
wn10_00_000032: true
wn10_00_000035: true
wn10_00_000055: true
wn10_00_000060: true
wn10_00_000075: true
wn10_00_000080: true
wn10_00_000090: true
wn10_00_000095: true
wn10_00_000105: true
wn10_00_000110: true
wn10_00_000115: true
wn10_00_000120: true
wn10_00_000130: true
wn10_00_000135: true
wn10_00_000140: true
wn10_00_000155: true
wn10_00_000160: true
wn10_00_000165: true
wn10_00_000170: true
wn10_00_000175: true
wn10_00_000190: true
wn10_00_000210: true
wn10_00_000220: true
wn10_00_000230: true
wn10_00_000250: true
wn10_AC_000005: true
wn10_AC_000010: true
wn10_AC_000015: true
wn10_AC_000020: true
wn10_AC_000025: true
wn10_AC_000030: true
wn10_AC_000035: true
wn10_AC_000040: true
wn10_AU_000005: true
wn10_AU_000010: true
wn10_AU_000030: true
wn10_AU_000035: true
wn10_AU_000040: true
wn10_AU_000045: true
wn10_AU_000050: true
wn10_AU_000054: true
wn10_AU_000060: true
wn10_AU_000065: true
wn10_AU_000070: true
wn10_AU_000075: true
wn10_AU_000080: true
wn10_AU_000081: true
wn10_AU_000082: true
wn10_AU_000083: true
wn10_AU_000084: true
wn10_AU_000085: true
wn10_AU_000090: true
wn10_AU_000100: true
wn10_AU_000105: true
wn10_AU_000107: true
wn10_AU_000110: true
wn10_AU_000115: true
wn10_AU_000120: true
wn10_AU_000130: true
wn10_AU_000135: true
wn10_AU_000140: true
wn10_AU_000150: true
wn10_AU_000155: true
wn10_AU_000160: true
wn10_AU_000500: true
wn10_AU_000505: true
wn10_AU_000510: true
wn10_AU_000515: true
wn10_AU_000520: true
wn10_AU_000525: true
wn10_AU_000550: true
wn10_AU_000555: true
wn10_AU_000560: true
wn10_AU_000565: true
wn10_AU_000570: true
wn10_AU_000575: true
wn10_AU_000580: true
wn10_CC_000005: true
wn10_CC_000007: true
wn10_CC_000010: true
wn10_CC_000020: true
wn10_CC_000025: true
wn10_CC_000037: true
wn10_CC_000038: true
wn10_CC_000039: true
wn10_CC_000040: true
wn10_CC_000044: true
wn10_CC_000050: true
wn10_CC_000052: true
wn10_CC_000055: true
wn10_CC_000060: true
wn10_CC_000065: true
wn10_CC_000066: true
wn10_CC_000068: true
wn10_CC_000085: true
wn10_CC_000090: true
wn10_CC_000100: true
wn10_CC_000105: true
wn10_CC_000110: true
wn10_CC_000115: true
wn10_CC_000120: true
wn10_CC_000130: true
wn10_CC_000145: true
wn10_CC_000150: true
wn10_CC_000165: true
wn10_CC_000195: true
wn10_CC_000200: true
wn10_CC_000204: true
wn10_CC_000205: true
wn10_CC_000210: true
wn10_CC_000215: true
wn10_CC_000225: true
wn10_CC_000230: true
wn10_CC_000235: true
wn10_CC_000238: true
wn10_CC_000245: true
wn10_CC_000250: true
wn10_CC_000252: true
wn10_CC_000255: true
wn10_CC_000260: true
wn10_CC_000270: true
wn10_CC_000275: true
wn10_CC_000280: true
wn10_CC_000285: true
wn10_CC_000290: true
wn10_CC_000295: true
wn10_CC_000300: true
wn10_CC_000305: true
wn10_CC_000310: true
wn10_CC_000320: true
wn10_CC_000325: true
wn10_CC_000326: true
wn10_CC_000328: true
wn10_CC_000335: true
wn10_CC_000350: true
wn10_CC_000355: true
wn10_CC_000360: true
wn10_CC_000365: true
wn10_CC_000370: true
wn10_CC_000385: true
wn10_EP_000020: true
wn10_EP_000030: true
wn10_EP_000040: true
wn10_EP_000050: true
wn10_EP_000060: true
wn10_EP_000070: true
wn10_EP_000080: true
wn10_EP_000090: true
wn10_EP_000100: true
wn10_EP_000110: true
wn10_EP_000120: true
wn10_EP_000130: true
wn10_EP_000140: true
wn10_EP_000150: true
wn10_EP_000160: true
wn10_EP_000170: true
wn10_EP_000180: true
wn10_EP_000190: true
wn10_EP_000200: true
wn10_EP_000220: true
wn10_EP_000230: true
wn10_EP_000240: true
wn10_EP_000250: true
wn10_EP_000260: true
wn10_EP_000270: true
wn10_EP_000280: true
wn10_EP_000290: true
wn10_EP_000300: true
wn10_EP_000310: true
wn10_PK_000005: true
wn10_PK_000010: true
wn10_PK_000015: true
wn10_PK_000020: true
wn10_RG_000005: true
wn10_SO_000005: true
wn10_SO_000010: true
wn10_SO_000015: true
wn10_SO_000020: true
wn10_SO_000025: true
wn10_SO_000030: true
wn10_SO_000035: true
wn10_SO_000040: true
wn10_SO_000045: true
wn10_SO_000060: true
wn10_SO_000070: true
wn10_SO_000075: true
wn10_SO_000095: true
wn10_SO_000100: true
wn10_SO_000110: true
wn10_SO_000120: true
wn10_SO_000160: true
wn10_SO_000167: true
wn10_SO_000180: true
wn10_SO_000185: true
wn10_SO_000190: true
wn10_SO_000210: true
wn10_SO_000215: true
wn10_SO_000220: true
wn10_SO_000230: true
wn10_SO_000245: true
wn10_SO_000250: true
wn10_SO_000251: true
wn10_SO_000255: true
wn10_SO_000260: true
wn10_SO_000265: true
wn10_SO_000270: true
wn10_SO_000275: true
wn10_SO_000280: true
wn10_UC_000020: true
wn10_UR_000005: true
wn10_UR_000010: true
wn10_UR_000025: true
wn10_UR_000030: true
wn10_UR_000035: true
wn10_UR_000040: true
wn10_UR_000050: true
wn10_UR_000055: true
wn10_UR_000060: true
wn10_UR_000070: true
wn10_UR_000075: true
wn10_UR_000080: true
wn10_UR_000085: true
wn10_UR_000090: true
wn10_UR_000095: true
wn10_UR_000100: true
wn10_UR_000110: true
wn10_UR_000120: true
wn10_UR_000125: true
wn10_UR_000130: true
wn10_UR_000140: true
wn10_UR_000145: true
wn10_UR_000150: true
wn10_UR_000160: true
wn10_UR_000165: true
wn10_CC_000327: true
````
#### CAT 3 Rules
````
wn10_00_000020: true
wn10_00_000065: true
wn10_00_000085: true
wn10_CC_000030: true
wn10_CC_000035: true
wn10_CC_000070: true
wn10_CC_000170: true
wn10_CC_000175: true
wn10_CC_000197: true
wn10_CC_000206: true
wn10_CC_000220: true
wn10_CC_000390: true
wn10_SO_000050: true
wn10_SO_000055: true
wn10_SO_000080: true
wn10_SO_000085: true
wn10_SO_000240: true
wn10_UC_000015: true
````
#### Variables related to what types of services should be running on Windows 10<br>True means Windows 10 will be running that server/service. 
`win10stig_web_server: false`

#### After running this role you should reboot. This control will toggle if you want to manually reboot the system after applying this role.<br>Value of true will always reboot after the role has run, value of false will prevent system from rebooting after the role has run.
`win10stig_always_reboot: true`


Variables related to individual tasks
-------------------------------------
### CAT1

#### WN10-00-000045<br>win10stig_av_sftw is the service name of the AV software you are using. This is Service Name, not Display Name<br>Windows Defender = WinDefend<br>To be STIG compliant you need to have either Windows Defender AV enabled/running or a 3rd party AV running (McAfee or Symantec for example)
`win10stig_av_sftw: WinDefend`

#### WN10-00-000145<br>wn10stig_dep_value is the value to set DEP to. To comply with STIG standards at least OptOut level needs to be set.<br>Value options are AlwaysOn or OptOut. If OptOut is used you will need to manually select what applications to opt out of DEP
`wn10stig_dep_value: AlwaysOn`

### CAT2

#### WN10-00-000031<br>win10stig_bitlocker_pin_type sets if you are using TPM PIN's for BitLockder<br>Values are UseTPMPIN or UseTPMKeyPIN
`win10stig_bitlocker_pin_type: UseTPMPIN`
#### win10stig_bitlocker_usetpmpin_value is the value set to the UseTPMPIN or UseTPMKeyPIN registry entries<br>Value of 2 is for Network Unlock and value of 1 is not Network Unlock
`win10stig_bitlocker_tpmpin_registry_value: 1`

#### WN10-00-000032<br>win10stig_bitlocker_min_pin_length is the minimum length for the BitLocker PIN<br>This value needs to be 6 or greater
`win10stig_bitlocker_min_pin_length: 6`

#### WN10-00-000135<br>win10stig_firewall_type is the firewall type that is being used on the host. The value of defender will search for the Windows Defender Firewall status, any other value will skip that check. When using defender please confirm your profiles align with the Defender Firewall STIG. When using a different firewall solution, please confirm it aligns with STIG compliance<br>THIS CONTROL DOES NOT SET PROFILE SETTINGS OF ANY KIND!!!
`win10stig_firewall_type: defender`

#### win10stig_account are all of the related account security settings<br>WN10-AC-000005<br>lockoutduration is the duration in minutes for an account to be locked after a certain number of failed login attempts.<br>To conform to STIG standards this value needs to be 15 minutes or greater<br>WN10-AC-000010<br>lockoutbadcount is the number of failed account login attempts before locking the account<br>To conform to STIG standards this value needs to be 3 or less<br>WN10-AC-000015<br>resetlockoutcount is the duration in minutes between failed login attempts for the counter to zero<br>To conform to STIG standards this value needs to be 15 minutes or greater<br>!!!!! Important !!!!!!!<br>The lockoutduration value has to be equal to or greater than resetlockoutcount value.<br>Failure to follow that standard will result in tasks failing since that is out of bounds for those settings in the OS<br>WN10-AC-000020<br>passwordhistory is the number of passwords to cycle through<br>To conform to STIG standards this needs to be set to 24<br>WN10-AC-000025<br>max_pass_age is the maximum age in days a password can be<br>To conform to STIG standards this needs to be 60 days or less<br>WN10-AC-000030<br>min_pass_age is the minimum password age in days<br>To conform to STIG standards this value of 1 or greater<br>WN10-AC-000035<br>min_pass_length is the minimum length in characters that a password can be<br>To conform to STIG standards this value needs to be 14 or greater
````
win10stig_account_settings:
    lockoutduration: 15
    lockoutbadcount: 3
    resetlockoutcount: 15
    passwordhistory: 24
    max_pass_age: 60
    min_pass_age: 1
    min_pass_length: 14
````
#### win10stig_audit_settings is the group of variables used to enable success/failure logging for various audit logging categories.<br>There will only be variables here for controls that don't have a corresponding success and failure STIG control<br>This gives control to the end user to set the required STIG value but also give flexibility to add the other setting if needed<br>WN10-AU-000030<br>security_group_mngmnt_include_failure set to false will set Security Group Management to log only successful changes to Security Group Management settings<br>security_group_mngmnt_include_failure set to true will set Security Group Management to log both successful and failed changes to Security Group Management settings<br>WN10-AU-000045<br>pnp_activity_include_failure set to false will set Plug and Play Events logging only to successful connections to external devices<br>pnp_activity_include_failure set to true will set Plug and Play Events logging to both successful and failed connections to external devices<br>WN10-AU-000050<br>process_creation_include_failure set to false will set Process Creation logging to log only successful process creation<br>process_creation_include_failure set to true will set Process Creation logging to log both successful and failed process creation<br>WN10-AU-000054<br>accnt_lockout_include_success set to false will set Account Lockout logging to log only failed Account Lockout events<br>accnt_lockout_include_success set to true will set Account Lockout<br>logging to log both successful and failed Account Lockout events<br>WN10-AU-000060<br>group_membership_include_failure set to false will set Group Membership logging to log only successful group membership changes<br>group_membership_include_failure set to true will set Group Membership logging to log both successful and failed group membership changes<br>WN10-AU-000065<br>logoff_include_failure set to false will set Logoff logging to log only successful logoffs<br>logoff_include_failure set to true will set Logoff logging to log both successful and failed logoffs<br>WN10-AU-000080<br>special_logon_include_failure set to false will set Special Logon to log only successful special logons<br>special_logon_include_failure set to true will set Special Logon to log both successful and failed special logons<br>WN10-AU-000100<br>audit_policy_change_include_failure set to false will set Audit Policy Change to log only successful changes to the audit policy<br>audit_policy_change_include_failure set to true will set Audit Policy Change to log both successful and failed changes to the audit policy<br>WN10-AU-000105<br>authentication_policy_change_include_failure set to false will set Authentication Policy Change to log only successful changes to the authentication policy<br>authentication_policy_change_include_failure Set to true will set Authentication Policy Change to log both successful and failed changes to the authentication policy<br>WN10-AU-000107<br>authorization_policy_change_include_failure set to false will set Authorization Policy Change to log only successful changes to the authorization policy<br>authorization_policy_change_include_failure set to true will set Authorization Policy Change to log both successful and failed changes to the authorization policy<br>WN10-AU-000120<br>ipsec_drive_include_success set to false will set IPSec Driver to log only failed events related to IPSec Driver<br>ipsec_drive_include_success set to true will set IPSec Driver to log both failed and successful events related to IPSec Driver<br>WN10-AU-000140<br>security_state_change_include_failure set to false will set Security State Change to log only successful events related to changes in the security state<br>security_state_change_include_failure set to true will set Security State Change to log both successful and failed events related to changes in the security state<br>WN10-AU-000150<br>security_system_extension_include_failure set to false will set Security System Extension to log only successful events related to extension codes being loaded by the security subsystem<br>security_system_extension_include_failure set to true will set Security System Extension to log both successful and failed events related to extension codes being loaded by the security subsystem<br>WN10-AU-000570<br>detailed_file_share_include_success set to false will set Detailed File Share to log only failed events related to accessing files and folders on a shared folder<br>detailed_file_share_include_success set to true will set Detailed File Share to log both failed and successful events related to accessing files and folders on a shared folder
````
win10stig_audit_settings:
    security_group_mngmnt_include_failure: false
    pnp_activity_include_failure: false
    process_creation_include_failure: false
    accnt_lockout_include_success: false
    group_membership_include_failure: false
    logoff_include_failure: false
    special_logon_include_failure: false
    audit_policy_change_include_failure: false
    authentication_policy_change_include_failure: false
    authorization_policy_change_include_failure: false
    ipsec_drive_include_success: false
    security_state_change_include_failure: false
    security_system_extension_include_failure: false
    detailed_file_share_include_success: false
````
#### wn10_AU_000500<br>win10stig_app_log_max_size is the max size in KB for Event Viewer Application Logs<br>To conform to STIG standards this value needs to be 32768 KB or greater
`win10stig_app_log_max_size: 32768`

##### wn10_AU_000505<br>win10stig_sec_log_max_size is the max size in KB for Event Viewer Security Logs<br>To conform to STIG standards this value needs to be 1024000 or greater
`win10stig_sec_log_max_size: 1024000`

#### win10stig_sys_log_max_size is the max size in KB for the Event Viewer System Logs
`win10stig_sys_log_max_size: 32768`

#### win10stig_boot_driver_init_policy is the default behavior for Early Launch Antimalware - Boot-Start Driver Initialization policy<br>Options are list below, a value of 7 (All) does not conform to STIG standards<br>1 - Good and unknown<br>3 - Good, uknown and bad but critical (Windows default)<br>8 - Good only
`win10stig_boot_driver_init_policy: 3`

#### WN10-CC-000205<br>win10stig_allow_telemetry_value is the value set to Allow Telemetry registry setting<br>To comply with STIG requirements please use only the settings below<br>0 - Security<br>1 - Basic<br>2 - Enhanced - This should only be used on Windows 10 v1709 or later
`win10stig_allow_telemetry_value: 1`

#### win10stig_min_pin_length is the minimum PIN length for setting authentication PIN's<br>This value needs to be 6 or greater to conform to STIG standards
`win10stig_min_pin_length: 6`

#### WN10-SO-000020<br>win10stig_new_administrator_name is the name the built-in Administrator account will be renamed to
`win10stig_new_administrator_name: newadmin`

#### WN10-SO-000025<br>win10stig_new_guest_name is the name the built-in Guest account will be renamed to
`win10stig_new_guest_name: newguest`

#### win10stig_inactivity_timeout is the machine inactivity limit in seconds.<br>To conform to STIG this value needs to be 900 seconds or less, excluding 0 which disables the inactivity limit
`win10stig_inactivity_timeout: 900`

#### win10stig_smartcard_remove_action is the value set to SmartCard removal actions<br>To conform to STIG standards please only use the two options below<br>1, this will lock the workstation when a SmartCeard is removed<br>2, this will force logoff when a SmartCard is removed
`win10stig_smartcard_remove_action: 1`

#### win10stig_max_pass_age is the maximum age in days for the local administrator<br>To conform to STIG this needs to be 60 days or less
`win10stig_max_pass_age: 60`

### CAT3

#### WN10-CC-000206<br>win10stig_dodownloadmod_domain: is the DODownloadMode variable for systems that are a member of a domain.<br>This can be any of the below values, the only available option that is not within STIG standards is Internet value of 3<br>HTTP Only = 0, LAN(1) = 1, Group (2) = 2, Simple (99) = 99<br>Documenation on values: https://admx.help/?Category=Windows_11_2022&Policy=Microsoft.Policies.DeliveryOptimization::DownloadMode
`win10stig_dodownloadmod_domain: 0`
#### win10stig_dodownloadmod_standalone is the DODownloadMode variable for systems that are in a stand-alone mode, not on a domain.<br>The can be the values below<br>Off (0) = 0 LAN (1) = 1
`win10stig_dodownloadmod_standalone: 0`

#### WN10-SO-000055<br>win10stig_max_pw_age is the maximum password age set in days.<br>To conform to STIG standards this needs to be set to 30 or less, excluding 0
`win10stig_max_pw_age: 30`

#### WN10-SO-000075 - CAT2<br>WN10-SO-000080 - CAT3<br>win10stig_legalnotice is the legal banner/notice displayed prior to a logon attempt
````
win10stig_legalnotice: |
    You are accessing a U.S. Government (USG) Information System (IS) that is provided for USG-authorized use only.

    By using this IS (which includes any device attached to this IS), you consent to the following conditions:

    -The USG routinely intercepts and monitors communications on this IS for purposes including, but not limited to, penetration testing, COMSEC monitoring, network operations and defense, personnel misconduct (PM), law enforcement (LE), and counterintelligence (CI) investigations.

    -At any time, the USG may inspect and seize data stored on this IS.

    -Communications using, or data stored on, this IS are not private, are subject to routine monitoring, interception, and search, and may be disclosed or used for any USG-authorized purpose.

    -This IS includes security measures (e.g., authentication and access controls) to protect USG interests--not for your personal benefit or privacy.

    -Notwithstanding the above, using this IS does not constitute consent to PM, LE or CI investigative searching or monitoring of the content of privileged communications, or work product, related to personal representation or services by attorneys, psychotherapists, or clergy, and their assistants. Such communications and work product are private and confidential. See User Agreement for details.
````
#### WN10-SO-000085<br>win10stig_cached_logon_count is the number of logons cached<br>To conform to STIG standards this needs to be set to 10 or less
`win10stig_cached_logon_count: 10`
