## What it does
Obtains the TGT (ticket-granting-ticket) for a given user.

## Remarks
None

## Requirements
You will need to have the credentials of the user. This credential can be the `password` or `NT hash` or secret key `RC4`/`AES128`/`AES256`

## Subcommands
None  

## Switches
* `-o`: Writes the TGT to file in KIRBI format

## Examples
* `pypykatz tgt <kerberos_url>`: Fetches the TGT
