# Github SSH Config

[Generating and Adding a New SSH Key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

The below instructions have been formulated from the above official Github docs.
Generating SSH key for @shamik-biswas-rft

**Generating ssh-keygen**\
```sh
ssh-keygen -t ed25519 -C shamik.biswas@refinitiv.com
```
```sh
eval "$(ssh-agent -s)"
```
```sh
exec ssh-agent bash
```
```sh
ssh-add ~/.ssh/id_ed25519
```

**Copy and paste the output of the below command in the ssh keys on Github**\
```sh
cat ~/.ssh/id_ed25519.pub | pbcopy
```

**Authenticate your ssh key**\
```sh
ssh -T git@github.com
```

**Successful authentication**\
`Hi shamik-biswas-rft! You've successfully authenticated, but GitHub does not provide shell access.`

## Signing commits

[Use ssh key to sign commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key#telling-git-about-your-ssh-key)

```sh
git config --global gpg.format ssh
```
```sh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
```
Sign all commit automatically.
```sh
git config --global commit.gpgsign true
```

