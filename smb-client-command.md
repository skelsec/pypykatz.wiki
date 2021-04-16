## What it does
Spawns an interactive SMB client.  

## Remarks
The client can be non-interactive if command(s) are supplied after the connection URL. It also supports dropping back to interactive mode if the special command `i` is supplied.

## Requirements
A working SMB connection URL

## Subcommands
None  

## Switches
* `url`: SMB connection URL. Please consult the [`Connection URL`](https://github.com/skelsec/pypykatz/wiki/Connection-URL) section
* `commands` : Optional parameter. If populated with commands then those commands will automatically execute after successful logon.
* `-v`: Verbosity

## Examples
* `pypykatz smb client 'smb2+ntlm-password://TEST\victim:Passw0rd!1@10.10.10.2'`: Spawns an interactive SMB client
* `pypykatz smb client 'smb2+ntlm-password://TEST\victim:Passw0rd!1@10.10.10.2' shares "use c$" ls`: Logs on to the target server at `10.10.10.2` and lists the shares, then opens `C$` and lists folder and files.
