# TA_sudo
sudo technology add-on (TA) for Splunk

This app provides sudo field extractions and normalisation to the Common Information Model.

——-

### OVERVIEW

- Release notes
- Support and resources

### INSTALLATION AND CONFIGURATION

- Requirements
- Installation
- Configuration

---

### OVERVIEW

#### Release notes

##### About this release

Version 0.1.x of TA_sudo is compatible with:

| Splunk Enterprise versions | 6.1+ |
| --- | --- |
| CIM | 4.0+ |
| Platforms | Platform independent |
| Vendor Products | Sudo |
| Lookup file changes | None |

##### Fixed issues

Version 0.1.2 of TA_sudo fixes the following issues:

- Added app icon
- Updated app description

##### Known issues

- None

#### Support and resources

Please post questions at <https://answers.splunk.com>, however this app is provided as is with no warranty, implied or otherwise; please see the LICENSE document for more information. Feedback about possible improvements and good news stories of how this app has helped your organisation are most welcome.

## INSTALLATION AND CONFIGURATION

### Requirements

#### Hardware requirements

- None

#### Software requirements

To function properly, TA_sudo requires the following software:

- Splunk Enterprise 6.1+
- Splunk Common Information Model 4.0+

### Installation

This app should be installed on all heavy forwarders, indexers and search heads in your environment as it has both index-time and search-time configurations.

This app will automatically change the sourcetype of sudo events with the sourcetype of "syslog" or "linux\_secure" into the "sudo" sourcetype. The principal reason for changing the sourcetype of sudo events is because both the _linux\_secure_ and _syslog_ sourcetypes are "overloaded" in the sense they are catch-alls for various log entry types with various formats. This is a problem when trying to normalise sudo events' action (and other fields) to the CIM. A sudo event is considered a failure if a message (_vendor\_action_ field) is provided (i.e. not null) between the _src\_user_ and _TTY_ fields, otherwise it's successful. In this way, Splunk would end up applying the action field with a value of "successful" to **non-sudo** linux_secure/syslog sourcetyped events, which would both conflict with other TAs and be erroneous.

The second reason a new sourcetype was used is because CIM acceleration is much more efficient when tagging events using indexed field values (i.e. the sourcetype) than a search string or eval expression. In large distributed environments with substantial syslog sourcetyped events, the impact of this can be significant.

The approach of using a sudo sourcetype is also advantageous because it prevents duplication of props to apply the same sudo extractions to multiple sourcetypes and requires less search-time field extraction overhead when searching syslog sourcetyped events.

### Configuration

No configuration is required, however it's recommended to start logging sudo events to their own file (i.e. /var/log/sudo - please see the sudo man page for instructions on how to do this) and ingest that with an inputs.conf monitor stanza, explicitly specifying the sourcetype of "sudo". For backwards compatibility with sudo events already indexed using the syslog or linux_secure sourcetypes, you could add the following local configs to the TA\_sudo app (keeping in mind the issues raised above):

    eventtypes.conf:

        [syslog_sudo_event]
        search = index=yourindex sourcetype=linux_secure OR sourcetype=syslog TERM("sudo")

    tags.conf:

        [eventtype=syslog_sudo_event]
        authentication = enabled
        privileged = enabled

    props.conf:
    
        [linux_secure]
        FIELDALIAS-ls_sudo_user = USER AS user
        FIELDALIAS-ls_sudo_src = host AS src
        FIELDALIAS-ls_sudo_dest = host AS dest
        FIELDALIAS-ls_sudo_app = sourcetype AS app
        REPORT-ls_sudo_src_user_action = sudo_src_user_action
        REPORT-ls_sudo_command = sudo_command
        EVAL-action = case(searchmatch("sudo"),if(isnull(vendor_action),"success","failure"))
        
        [syslog]
        FIELDALIAS-syslog_sudo_user = USER AS user
        FIELDALIAS-syslog_sudo_src = host AS src
        FIELDALIAS-syslog_sudo_dest = host AS dest
        FIELDALIAS-syslog_sudo_app = sourcetype AS app
        REPORT-syslog_sudo_src_user_action = sudo_src_user_action
        REPORT-syslog_sudo_command = sudo_command
        EVAL-action = case(searchmatch("sudo"),if(isnull(vendor_action),"success","failure"))

#### Enterprise Security

When Enterprise Security is installed in the same search environment as other apps, it automatically modifies their metadata (specifically, it adds 'import' - please see [here](http://docs.splunk.com/Documentation/ES/latest/Install/InstallTechnologyAdd-ons#Use_the_Update_ES_modular_input) for more information). This can cause apps to not "see" the search-time artefacts (such as lookups) of other apps.

If using the app in the same search environment as ES, the app import regex needs to be changed to support TAs that use the underscore naming convention. Please modify SplunkEnterpriseSecuritySuite/local/inputs.conf to include:

    [app_imports_update://update_es]
    disabled = 0
    app_regex = (appsbrowser)|(search)|([ST]A[-_].*)|(Splunk_[ST]A_.*)|(DA-ESS-.*)|(Splunk_DA-ESS_.*)