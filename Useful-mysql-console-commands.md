## Logging in

```
mysql -u root -p
```

And enter password.


## Import SQL file

```
mysql -u username -p database_name < file.sql
```


## Wordpress

### Update the `siteurl` and `home` rows in `wp_options` table

```
UPDATE wp_options
  SET option_value = "http://178.79.155.111"
  WHERE option_id = 1 OR option_id = 2;
```

### View the `siteurl` and `home` rows in `wp_options` table

```
SELECT * 
  FROM wp_options 
  WHERE option_name = "siteurl"
  OR option_name = "home";
```