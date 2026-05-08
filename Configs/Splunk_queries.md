# Splunk Detection Queries

## Failed RDP Logins
index=* EventCode=4625

## Successful Logins
index=* EventCode=4624

## PowerShell Activity
index=* powershell

## Sysmon Process Creation
index=* EventCode=1

## PowerShell Script Block Logging
index=* EventCode=4104