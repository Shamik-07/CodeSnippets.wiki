# Installation of Git Credential Manager
[Official Link for Ubuntu](https://github.com/GitCredentialManager/git-credential-manager/blob/release/docs/install.md#debian-package)
* Download the [latest](https://github.com/GitCredentialManager/git-credential-manager/releases) package
* `sudo dpkg -i <path-to-package>`
* `git-credential-manager configure`

[Official Link for Credential Stores](https://github.com/git-ecosystem/git-credential-manager/blob/release/docs/credstores.md)

## Store Credentials in pass and initialise it as a git repository to track your saved passwords
For more details on [pass](https://www.passwordstore.org/)
* `sudo apt install pass`
* `export GCM_CREDENTIAL_STORE=gpg`
or `git config --global credential.credentialStore gpg`


* `gpg --gen-key`

**One can always list all the gpg generated keys `gpg --list-keys`**

* `pass init <gpg-public-id>`
e.g. `pass init 0086A77440BBA63....`
* `pass git init`

In case you are facing this error:

`fatal: GPG_TTY is not set; add `export GPG_TTY=$(tty)` to your profile.` do the following:

`export GPG_TTY=$(tty)` or even better add it to your `.bashrc`
