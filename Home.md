Welcome to the O365D2MTTools wiki!

# Description
O365D2MTTools is a PowerShell module to assist in aiding a mailbox migration from O365D or on premise dedicated environment, to an Office365 MT environment.   The functions can be used on their own, or to be used in a script as needed.
# PowerShell Cmdlets
* **Export-D2MTMailboxPermission** - Export Mailbox Permissions from D Mailbox
* **Import-D2MTMailboxPermission **- Import Mailbox Permissions from Exported Permissions into MT Mailbox
* **Format-D2MTExportedMailboxPermission** - Format Exported Permissions to prepare for Import
* **Grant-D2MTMailboxPermission** - Grant Mailbox and Recipient permissions on Exchange Online MT Mailbox
* **Resolve-D2MTMigratedMailboxPermission** - Resolve unidentified SIDS on mailbox to security principals