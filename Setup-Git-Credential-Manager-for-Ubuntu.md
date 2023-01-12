# Installation of Git Credential Manager
[Official Link for Ubuntu](https://github.com/GitCredentialManager/git-credential-manager/blob/release/docs/install.md#debian-package)
* Download the [latest](https://github.com/GitCredentialManager/git-credential-manager/releases) package
* `sudo dpkg -i <path-to-package>`
* `git-credential-manager configure`

## Store Credentials in pass and initialise it as a git repository to track your saved passwords
For more details on [pass](https://www.passwordstore.org/)
* `sudo apt install pass`
**Copy the public key id for future reference**
* `gpg --gen-key`
**One can always list all the gpg generated keys `gpg --list-keys`**
* `pass init "<first 6 chars of gpg-public-id> and whatever else string you want"`
e.g. `pass init "B430F0 Password Storage Key"`
* `pass git init`