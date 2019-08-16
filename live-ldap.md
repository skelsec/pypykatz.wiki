## What it does
LDAP related commands. 

## Remarks
This needs a bit of rework, currently only supporting netNTLM login which could be disabled in your domain.

## Requirements
None
## Subcommands
* `spn` : Lists domain users prone to SPNRoast attack  
* `asrep` : Lists domain users prone to ASREPRoast attack  
* `dump` : Gathers all users and information in the domain.  
* `custom` : Run your own LDAP search filter against the DC. 
## Switches
* `-dc-ip` : IP address or hostname of the LDAP server. Optional.
* `-o`: Write results to file, instead of printing it to STDOUT. Recommended in `dump` mode
* `-a`: `dump` and `custom` mode only. LDAP attributes to display. Can be stacked
* `-f`: `custom` mode only. LDAP search filter

## Examples
* `pypykatz live ldap spn`: Lists domain users prone to SPNRoast attack
* `pypykatz live ldap asrep`: Lists domain users prone to ASREPRoast attack
* `pypykatz live ldap dump`: Gathers all users and information in the domain
* `pypykatz live ldap custom -f (sAMAccountName=*) -a sAMAccountName`: Prints all objects in the LDAP forest having a username.