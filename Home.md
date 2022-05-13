## Deployment Procedure

1. set database config and copy source to remote host:

```
rsync -av -e ssh --exclude='.vscode' --exclude='.git' --exclude='.github'  --exclude='.vscode' /home/chris/src/brewcompetitiononlineentry/ wgsite:/home/westdpkj/comps.westgatebrewers.org
```

2. set database config and `scp .htaccess` to remote host
3. fix remote permissions:

```
ssh wgsite
cd comps.westgatebrewers.org
find . -type d -exec chmod 755 {} +
```

4. go through setup routine

| Problems saving information or random blank pages?|
|---|
| set `define('DEBUG', TRUE)` in `paths.php:90` to display errors and fix as required |


5. disable `$setup_free_access`
6. setup recaptcha v2, "I'm not a robot" Checkbox site keys
7. edit `includes/constants.inc.php` to put Australia at the front of the list, where it should be. Aussie Aussie Aussie oi oi oi.


**Not working? Problems?**: follow hint under step four above.