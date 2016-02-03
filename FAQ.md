1. Why is the "sudo" sourcetype used?

    The principal reason for changing the sourcetype of sudo events is because both the _linux\_secure_ and _syslog_ sourcetypes are "overloaded" in the sense they are catch-alls for various log entry types with various formats. This is a problem when trying to normalise sudo events' action (and other fields) to the CIM. A sudo event is considered a failure if a message (_vendor\_action_ field) is provided (i.e. not null) between the _src\_user_ and _TTY_ fields, otherwise it's successful. In this way, Splunk would end up applying the action field with a value of "successful" to **non-sudo** linux_secure/syslog sourcetyped events, which would both conflict with other TAs and be erroneous.

    The second reason a new sourcetype was used is because CIM acceleration is much more efficient when tagging events using indexed field values (i.e. the sourcetype) than a search string or eval expression. In large distributed environments with substantial syslog sourcetyped events, the impact of this can be significant.

    The approach of using a sudo sourcetype is also advantageous because it prevents duplication of props to apply the same sudo extractions to multiple sourcetypes and requires less search-time field extraction overhead when searching syslog sourcetyped events.

1. How can I apply this app to events already indexed?

    It's recommended to start logging sudo events to their own file (i.e. /var/log/sudo - please see the sudo man page for instructions on how to do this) and ingest that with an inputs.conf monitor stanza, explicitly specifying the sourcetype of "sudo". For backwards compatibility, you could add the following local configs to the TA\_sudo app (keeping in mind the issues raised above):

    _eventtypes.conf:_

        [syslog_sudo_event]
        search = index=yourindex sourcetype=linux_secure OR sourcetype=syslog TERM("sudo")

    _tags.conf:_

        [eventtype=syslog_sudo_event]
        authentication = enabled
        privileged = enabled

    _props.conf:_
    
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