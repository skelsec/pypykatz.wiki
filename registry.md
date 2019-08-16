## What it does
Obtains the credentials / secrets / other info from registry hive files.

## Remarks
At least the `SYSTEM` hive must be supplied.

## Requirements
None

## Subcommands
None  
## Switches
* `--sam <SAM_hive_file_path>`: Parses local user hashes from `SAM` hive file
* `--security <SECURITY_hive_file_path>`: Parses DCC hashes and LSA secrets from `SECURITY` hive file
* `--software <SOFTWARE_hive_file_path>`: Parses defult user and domain `SOFTWARE` hive file
* `--json` : Switches the output to JSON format, both in STDOUT and in FILE output modes
* `-o`: Write results to file, instead of printing it to STDOUT

## Examples
* `pypykatz registry <SYSTEM_hive_file_path>`: Prints bootkey to STDOUT
* `pypykatz registry <SYSTEM_hive_file_path> --sam <SAM_hive_file_path> --security <SECURITY_hive_file_path>`: Prints out the secrets from SAM and SECURITY hives
* `pypykatz registry <SYSTEM_hive_file_path> --sam <SAM> --security <SECURITY> -o <output_file>`: Writes all credentials to `<output_file>`
* `pypykatz registry <SYSTEM_hive_file_path> --sam <SAM> --security <SECURITY> -o <output_file> --json`: Writes all credentials to `<output_file>` in JSON format