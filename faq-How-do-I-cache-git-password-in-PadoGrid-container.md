## I'm using PadoGrid container. How do I cache git token/password?

You can use Git Credential Manager (GCM) to cache Git tokens. The PadoGrid container has GCM already installed.

First, generate a GPG key as follows.

```bash
gpg --gen-key
gpg --list-keys
```

Output:

```console
pub   rsa3072 2022-11-27 [SC] [expires: 2024-11-26]
      AAF92CEF6626BCF69B29A2824CB4C718295D4947
uid           [ultimate] testing <foo@foo.com>
sub   rsa3072 2022-11-27 [E] [expires: 2024-11-26]
```

Once a key is generated, initialize the password storage using the public key ID.

```bash
# Public key ID from the example
pass init AAF92CEF6626BCF69B29A2824CB4C718295D4947
```

After you use your Git password or personal access token for once, it will be encrypted and cached in the password storage created by the above `pass` command.
