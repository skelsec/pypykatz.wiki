## What it does
LDAP related commands. 

## Remarks
This needs a bit of rework, currently only supporting password and NTLM login. Latter could be disabled in your domain.

## Requirements
Valid LDAP credentials. the ldap command will expect the credentials in the [ConnectionString](https://github.com/skelsec/pypykatz/wiki/connection-string) format.

## Subcommands
* `spn` : Lists domain users prone to SPNRoast attack  
* `asrep` : Lists domain users prone to ASREPRoast attack  
* `dump` : Gathers all users and information in the domain.  
* `custom` : Run your own LDAP search filter against the DC. 

## Switches
* `-o`: Write results to file, instead of printing it to STDOUT. Recommended in `dump` mode
* `-a`: `dump` and `custom` mode only. LDAP attributes to display. Can be stacked
* `-f`: `custom` mode only. LDAP search filter

## Examples
* `pypykatz ldap TEST/victim/pw:@10.10.10.2 spn`: Lists domain users prone to SPNRoast attack
* `pypykatz ldap TEST/victim/pw:@10.10.10.2 asrep`: Lists domain users prone to ASREPRoast attack
* `pypykatz ldap TEST/victim/pw:@10.10.10.2 dump`: Gathers all users and information in the domain
* `pypykatz ldap TEST/victim/pw:@10.10.10.2 custom -f (sAMAccountName=*) -a sAMAccountName`: Prints all objects in the LDAP forest having a username.