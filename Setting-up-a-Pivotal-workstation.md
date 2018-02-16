## How to reimage and setup a new CAPI workstation in a Pivotal office

1. Plug in dongle from CF Admins, and attach your ethernet cable
1. Restart your machine, and hold down the “option” key
1. Choose the CF network drive. It may take a second to pop up.
1. Choose “Sierra” from the list of deployable things, and take note of the password
1. When finished, log in with the temporary password
1. Change the password to the team workstation password
1. In the top-left menu, choose “About this mac” and click “Software Updates”. Upgrade to High Sierra.
1. Open terminal
1. Run 
```bash
bash "$(https://raw.githubusercontent.com/cloudfoundry/capi-workspace/master/initial_bootstrap.sh)"
``` 
to install foundational tools like git and brew.
1. Run 
```bash
git clone https://github.com/cloudfoundry/capi-workspace.git
```