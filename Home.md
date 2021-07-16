## Deployment Procedure

1. set database config and `scp -r *` to remote host
2. set database config and `scp .htaccess` to remote host
3. fix remote permissions:

```
ssh wgsite
cd comps.westgatebrewers.org
find . -type d -exec chmod 755 {} +
```

4. go through setup routine
5. disable `$setup_free_access`
6. setup recaptcha v2, tick-a-box site keys
7. edit `includes/constants.inc.php` to put Australia at the front of the list, where it should be. Aussie Aussie Aussie oi oi oi.