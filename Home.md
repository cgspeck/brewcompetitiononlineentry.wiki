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
8. setup custom styles

**Not working? Problems?**: follow hint under step four above.

## Changing Category Limit

This is a custom feature on our `v2.4.0.3-westgate`. To change it, modify the `$category_limit` variable in the `limit_category` function, `lib/common.lib.php#3202`:

```php
function limit_category($style_num, $uid)
{
	/*
	$style_num = "style number" as computed by limit_subcategory function above.
	*/
	$category_limit = 2;

```

## Setting Up Custom Styles

### Direct insert with v2.4.0.3 compatible schema

Use this SQL to create Speciality Stout category and sub-categories (valid for v2.4.0.3):

```sql
INSERT INTO `styles` (`brewStyleGroup`, `brewStyleNum`, `brewStyle`, `brewStyleCategory`, `brewStyleVersion`, `brewStyleOG`, `brewStyleOGMax`, `brewStyleFG`, `brewStyleFGMax`, `brewStyleABV`, `brewStyleABVMax`, `brewStyleIBU`, `brewStyleIBUMax`, `brewStyleSRM`, `brewStyleSRMMax`, `brewStyleType`, `brewStyleInfo`, `brewStyleLink`, `brewStyleActive`, `brewStyleOwn`, `brewStyleReqSpec`, `brewStyleStrength`, `brewStyleCarb`, `brewStyleSweet`, `brewStyleTags`, `brewStyleComEx`, `brewStyleEntry`) VALUES
(705, '21', '001', 'Specialty Porter', 'Specialty', 'AABC', '1.040', '1.090', '1.008', '1.0124', '4.0', '9.5', '18', '50', '17', '40', '1', NULL, NULL, 'Y', 'bcoe', 1, 0, 0, 0, NULL, NULL, '<p>\r\n Beers in this category may use ingredients or processes that would be out of style in any other category. To assist judging of the specialty category entrants should also specify which AABC style their beer fits into from the list below:\r\n</p>\r\n<ul>\r\n <li>17.1 Fruit Beer</li>\r\n <li>17.2 Spice, Herb or vegetable Beer</li>\r\n <li>18.2 Classic Style Smoked Beer</li>\r\n <li>18.3 Specialty Smoked Beer</li>\r\n <li>18.4 Wood Aged Beer</li>\r\n <li>18.5 Specialty Wood Aged Beer</li>\r\n <li>18.6 Belgian Specialty Ale</li>\r\n <li>18.9 Experimental Beer</li>\r\n</ul>\r\n<p>\r\n All Specialty entries <b>must</b> have their ingredients listed along with a description of any special processes used.\r\n</p>'),
(706, '21', '002', 'Specialty Stout', 'Specialty', 'AABC', '1.036', '1.065', '1.007', '1.024', '4.0', '6.5', '20', '50', '22', '45', '1', NULL, NULL, 'Y', 'bcoe', 1, 0, 0, 0, NULL, NULL, '<p>\r\n Beers in this category may use ingredients or processes that would be out of style in any other category. To assist judging of the specialty category entrants should also specify which AABC style their beer fits into from the list below:\r\n</p>\r\n<ul>\r\n <li>17.1 Fruit Beer</li>\r\n <li>17.2 Spice, Herb or vegetable Beer</li>\r\n <li>18.2 Classic Style Smoked Beer</li>\r\n <li>18.3 Specialty Smoked Beer</li>\r\n <li>18.4 Wood Aged Beer</li>\r\n <li>18.5 Specialty Wood Aged Beer</li>\r\n <li>18.6 Belgian Specialty Ale</li>\r\n <li>18.9 Experimental Beer</li>\r\n</ul>\r\n<p>\r\n All Specialty entries <b>must</b> have their ingredients listed along with a description of any special processes used.\r\n</p>'),
(707, '21', '003', 'Specialty Strong Stout', 'Specialty', 'AABC', '1.050', '1.115', '1.010', '1.030', '5.0', '12.0', '30', '90', '30', '40', '1', NULL, NULL, 'Y', 'bcoe', 1, 0, 0, 0, NULL, NULL, '<p>\r\n Beers in this category may use ingredients or processes that would be out of style in any other category. To assist judging of the specialty category entrants should also specify which AABC style their beer fits into from the list below:\r\n</p>\r\n<ul>\r\n <li>17.1 Fruit Beer</li>\r\n <li>17.2 Spice, Herb or vegetable Beer</li>\r\n <li>18.2 Classic Style Smoked Beer</li>\r\n <li>18.3 Specialty Smoked Beer</li>\r\n <li>18.4 Wood Aged Beer</li>\r\n <li>18.5 Specialty Wood Aged Beer</li>\r\n <li>18.6 Belgian Specialty Ale</li>\r\n <li>18.9 Experimental Beer</li>\r\n</ul>\r\n<p>\r\n All Specialty entries <b>must</b> have their ingredients listed along with a description of any special processes used.\r\n</p>');
```

### Update non-compatible schema

If the code above no longer functions (e.g. newer schema has new or renamed mandatory fields) then use these queries:

a) combine manually created custom styles into single category:

```sql
UPDATE `styles`
SET
    `brewStyleNum` = '002',
    `brewStyleGroup` = '21'
WHERE
    `id` = 706;

UPDATE `styles`
SET
    `brewStyleNum` = '003',
    `brewStyleGroup` = '21'
WHERE
    `id` = 707;
```

b) update required info field with HTML text:

```sql
UPDATE `styles` 
SET `brewStyleEntry` = '<p>\r\n Beers in this category may use ingredients or processes that would be out of style in any other category. To assist judging of the specialty category entrants should also specify which AABC style their beer fits in to from the list below:\r\n</p>\r\n<ul>\r\n <li>17.1 Fruit Beer</li>\r\n <li>17.2 Spice, Herb or vegetable Beer</li>\r\n <li>18.2 Classic Style Smoked Beer</li>\r\n <li>18.3 Specialty Smoked Beer</li>\r\n <li>18.4 Wood Aged Beer</li>\r\n <li>18.5 Specialty Wood Aged Beer</li>\r\n <li>18.6 Belgian Specialty Ale</li>\r\n <li>18.9 Experimental Beer</li>\r\n</ul>\r\n<p>\r\n All entries must have a description of what special ingredients or processes have been used.\r\n</p>\r\n' 
WHERE `styles`.`id` IN (705, 706, 707);
```