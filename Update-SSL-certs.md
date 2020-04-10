## Background
The SSL certs for *-etd.library.emory.edu must be provided by Emory because they are for an `emory.edu` domain. We have nagios monitoring that should give us lots of lead time to know when they will expire. When the SSL certs are less than a few months from expiring, ask someone at Emory to give us updated certs. These are usually provided via email, slack, or a freshdesk ticket.

## How to update the certs
1. Start with qa-etd.library.emory.edu. Do all the steps there, to ensure everything works as expected, then go back and repeat for staging, and if all of that goes smoothly move on to production.
2. Ensure you have an AMI snapshot of the system, in case anything goes wrong you can restore to that and start over.
3. Check out the `emory-cm` github repository at https://github.com/curationexperts/emory-cm. Make sure to follow the instructions in the README there about checking it out recursively: `git clone --recurse git@github.com:curationexperts/emory-cm.git`
4. Ensure you have the DCE ansible vault password. It should go into a file called `~/.vault_pass.txt` on your local system, and you should have a line like `export ANSIBLE_VAULT_PASSWORD_FILE=~/.vault_pass.txt` in your `.bashrc` or `.zshrc` file, whatever you use to set up your UNIX environment.
5. 