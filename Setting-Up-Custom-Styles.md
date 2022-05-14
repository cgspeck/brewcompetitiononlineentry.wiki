## Direct insert with v2.4.0.3 compatible schema

Use this SQL to create Speciality Stout category and sub-categories (valid for v2.4.0.3):

```sql
INSERT INTO `styles` (`brewStyleGroup`, `brewStyleNum`, `brewStyle`, `brewStyleCategory`, `brewStyleVersion`, `brewStyleOG`, `brewStyleOGMax`, `brewStyleFG`, `brewStyleFGMax`, `brewStyleABV`, `brewStyleABVMax`, `brewStyleIBU`, `brewStyleIBUMax`, `brewStyleSRM`, `brewStyleSRMMax`, `brewStyleType`, `brewStyleInfo`, `brewStyleLink`, `brewStyleActive`, `brewStyleOwn`, `brewStyleReqSpec`, `brewStyleStrength`, `brewStyleCarb`, `brewStyleSweet`, `brewStyleTags`, `brewStyleComEx`, `brewStyleEntry`) VALUES
('21', '001', 'Speciality Porter', NULL, 'AABC', '1.040', '1.090', '1.008', '1.0124', '4.0', '9.5', '18', '50', '17', '40', '1', NULL, NULL, 'Y', 'custom', 1, 0, 0, 0, NULL, NULL, '<p>\r\n Beers in this category may use ingredients or processes that would be out of style in any other category. To assist judging of the specialty category entrants should also specify which AABC style their beer fits in to from the list below:\r\n</p>\r\n<ul>\r\n <li>17.1 Fruit Beer</li>\r\n <li>17.2 Spice, Herb or vegetable Beer</li>\r\n <li>18.2 Classic Style Smoked Beer</li>\r\n <li>18.3 Specialty Smoked Beer</li>\r\n <li>18.4 Wood Aged Beer</li>\r\n <li>18.5 Specialty Wood Aged Beer</li>\r\n <li>18.6 Belgian Specialty Ale</li>\r\n <li>18.9 Experimental Beer</li>\r\n</ul>\r\n<p>\r\n All entries must have a description of what special ingredients or processes have been used.\r\n</p>\r\n'),
('21', '001', 'Specialty Stout', NULL, 'AABC', '1.036', '1.065', '1.007', '1.024', '4.0', '6.5', '20', '50', '22', '45', '1', NULL, NULL, 'Y', 'custom', 1, 0, 0, 0, NULL, NULL, '<p>\r\n Beers in this category may use ingredients or processes that would be out of style in any other category. To assist judging of the specialty category entrants should also specify which AABC style their beer fits in to from the list below:\r\n</p>\r\n<ul>\r\n <li>17.1 Fruit Beer</li>\r\n <li>17.2 Spice, Herb or vegetable Beer</li>\r\n <li>18.2 Classic Style Smoked Beer</li>\r\n <li>18.3 Specialty Smoked Beer</li>\r\n <li>18.4 Wood Aged Beer</li>\r\n <li>18.5 Specialty Wood Aged Beer</li>\r\n <li>18.6 Belgian Specialty Ale</li>\r\n <li>18.9 Experimental Beer</li>\r\n</ul>\r\n<p>\r\n All entries must have a description of what special ingredients or processes have been used.\r\n</p>\r\n'),
('21', '001', 'Specialty Strong Stout', NULL, 'AABC', '1.050', '1.115', '1.010', '1.030', '5.0', '12.0', '30', '90', '30', '40', '1', NULL, NULL, 'Y', 'custom', 1, 0, 0, 0, NULL, NULL, '<p>\r\n Beers in this category may use ingredients or processes that would be out of style in any other category. To assist judging of the specialty category entrants should also specify which AABC style their beer fits in to from the list below:\r\n</p>\r\n<ul>\r\n <li>17.1 Fruit Beer</li>\r\n <li>17.2 Spice, Herb or vegetable Beer</li>\r\n <li>18.2 Classic Style Smoked Beer</li>\r\n <li>18.3 Specialty Smoked Beer</li>\r\n <li>18.4 Wood Aged Beer</li>\r\n <li>18.5 Specialty Wood Aged Beer</li>\r\n <li>18.6 Belgian Specialty Ale</li>\r\n <li>18.9 Experimental Beer</li>\r\n</ul>\r\n<p>\r\n All entries must have a description of what special ingredients or processes have been used.\r\n</p>\r\n');
```

## Update non-compatible schema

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