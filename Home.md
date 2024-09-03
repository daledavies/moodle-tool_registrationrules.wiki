**High level requirements**

    • List of rules implemented as subplugins.
    • Checks happen at end of signup flow before user account is created.
    • Will be configurable how the system will react to scores returned from checks. If it will block users, or report to admins. Ho will we implement the configuration options?
    • Implement allow list of IP addresses/ranges and block list to override checking process and automatically allow or block new users on those IPs.
    • Implement framework, reports and settings pages with a few PoC subplugins, can add new checks/subplugins in future.
    • Sub-plugins will have their own settings, can we allow multiple instances of subplugins with different settings.
    • When blocked, the details of why should be presented to the user with a message explaining who to contact if this is an error.
    • Configurable list of auth methods where this will interrupt the signup flow?
    • Simple threshold for blocking, above x of y failures results in a block – this threshold can be configurable.
    • Possible – add weighting for rules.
    • Expose an API for other types of plugin and/or forms to use the checks.

**Potential rule plugins**

    • honeypot field on signup form
    • minimum time allowed for completing signup form
    • block disposable email domains
    • project honeypot http blacklist
    • stopforumspam

**MVP**

    • At least 2 rules implemented
    • User is hard blocked
    • Details are stored