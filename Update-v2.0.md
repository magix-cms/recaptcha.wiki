```sql
ALTER TABLE `mc_recaptcha` ADD `version` SMALLINT(2) 
UNSIGNED NOT NULL DEFAULT '2' AFTER `secret`; 
```