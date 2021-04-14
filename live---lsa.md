## What it does
Obtains the credentials stored in the LSASS.exe process.  

## Remarks
By default this command doesn't dump the kerberos tickets, you will need to supply `-k` switch and provide a directory.

## Requirements
Administrative privileges, OR a user account that has SE_DEBUG privilege enabled.

## Subcommands
None  

## Switches
* `--json` : Switches the output to JSON format, both in STDOUT and in FILE output modes
* `--grep` or `-g` : Switches the output to a greppable format, both in STDOUT and in FILE output modes
* `-o` : Write results to file, instead of printing it to STDOUT
* `-k` : Dumps the kerberos tickets to a given folder.
* `--method` : Selects which method to be used when opening the LSASS process. `handledup` is more stealthy but will not always work.
* `-p` : Specifies which LSASS packages to parse. Default: `all` 


## Examples
* `pypykatz live lsa`: Prints all credentials to STDOUT
* `pypykatz live lsa --json`: Prints all credentials to STDOUT in JSON format
* `pypykatz live lsa -o <output_dir>`: Writes all credentials to `<output_dir>`
* `pypykatz live lsa -o <output_dir> -k <kerberos_dir>`: Writes all credentials to `<output_dir>` and dumps all tickets to `<kerberos_dir>`