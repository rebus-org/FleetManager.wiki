## Teams

In Fleet Manager, you're most likely part of a team, as this is the recommended way of managing users and their access to accounts.

Teams offer a model where accounts (i.e. individual environments/systems/networks) can be created and "hosted", thus giving all members of the team access.

Team members can have one of two roles:

1. Member – can only view information on the team
1. Administrator – can create accounts, invite other members, and promote members from Member to Administrator

## Accounts

Accounts in Fleet Manager are whatever you want them to be 🙂 they're essentially a namespace, as every queue, machine, message ID etc. is assumed to exist within an account.

Typically, you want at least one Account for each environment (like development/test/staging/production) you have, but you might also want Accounts for each application you have running if they're comprised of many bus instances/queues/machines.

_Each Rebus instance configured to forward events to Fleet Manager will forward its events to a specific account!_ – which one is determined by an account ID embedded in the API key you use to configure the plugin.