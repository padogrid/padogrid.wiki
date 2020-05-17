**[◀️ User Bundle Catalogs](User-Bundle-Catalogs) :link: [Gitea Repos ▶️](Gitea-Repos)**

---

## Adding `ssh` Public Keys in GitHub

If you have private bundle repos then you can access them by deploying your `ssh` public key to your GitHub account. 

- Copy the `~/.ssh/id_rsa.pub` contents.
- From your browser, go to your GitHub repo.
  - Select the *Settings* tab.
  - Select the *Deploy keys* option from the left pane.
  - Select the *Add deploy key* button.
  - Enter a name for your key in the *Title* field.
  - Paste the key contents in the *Key* field.
  - Select the *Add key* button to save the key.

You can also allow other users to access your private repos by adding their public keys.

## Configuring GitHub `ssh` as Default

If you want to default to `ssh` for connecting to GitHub then set the `GITHUB_PRIVATE_REPO_ENABLED` environment variable to `"true"` in the `~/.padogrid/setenv.sh` file as follows.

```bash
vi ~/.padogrid/setenv.sh
```

Set `GITHUB_PRIVATE_REPO_ENABLED` to `"true"`.

```bash
#
# Enter "true" to use ssh to clone GitHub repos, "false" to use https.
#
GITHUB_PRIVATE_REPO_ENABLED="true"
```

## Running `install_bundle` with `ssh`

You can also use the `-connect ssh` option to connect to GitHub via `ssh` instead of setting the `GITHUB_PRIVATE_REPO_ENABLED` environment variable. For example, the following downloads and installs the specified bundle via `ssh` from the `user1`'s GitHub account.

```bash
install_bundle -connect ssh -user user1 -download bundle-hazelcast-4-k8s-minishift
```

---

**[◀️ User Bundle Catalogs](User-Bundle-Catalogs) :link: [Gitea Repos ▶️](Gitea-Repos)**

