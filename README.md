# minixstats

Server status of my Minix server.

## Additional config

Additional config is needed for this repository.

Please setup the SSH key as follows (create the key if not already created):

```sh
git config core.sshCommand "ssh -i ~/.ssh/minixstats_id_ed25519 -o IdentitiesOnly=yes"
```

Then, add the public key in SSH Key section in GitHub. Write permission is needed.

