## Deployment Procedure

1. checkout the westgate edition of the latest release

* at the time of writing it is `v2.4.0.3-westgate`
* should there be a newer release, rebase `v2.4.0.3-westgate` branch off new tag, then create a new branch based off the updated tag and push to this repo

2. set database config and copy source to remote host:

```
rsync -av -e ssh --exclude='.vscode' --exclude='.git' --exclude='.github'  --exclude='.vscode' /home/chris/src/brewcompetitiononlineentry/ wgsite:/home/westdpkj/comps.westgatebrewers.org
```

3. set database config and `scp .htaccess` to remote host
4. fix remote permissions:

```
ssh wgsite
cd comps.westgatebrewers.org
find . -type d -exec chmod 755 {} +
```

5. go through setup routine

| Problems saving information or random blank pages?|
|---|
| set `define('DEBUG', TRUE)` in `paths.php:90` to display errors and fix as required |


6. disable `$setup_free_access`
7. setup recaptcha v2, "I'm not a robot" Checkbox site keys
8. [setup custom styles](https://github.com/cgspeck/brewcompetitiononlineentry/wiki/Setting-Up-Custom-Styles)

**Not working? Problems?**: follow hint under step four above.