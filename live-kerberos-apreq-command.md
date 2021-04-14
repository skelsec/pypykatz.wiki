## What it does
Obtains the TGS ticket and session key in APREQ format for a given service using the current user.

## Remarks
None

## Requirements
* the SPN string for the target service

## Subcommands
None  

## Switches
* `-o`: Writes the TGT to file in KIRBI format

## Examples
* `pypykatz live kerberos apreq HOST/win2019AD@TEST.corp`: Fetches a APREQ for the service `HOST/win2019AD@TEST.corp` 
