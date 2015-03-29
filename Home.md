Here is how I created the MySQL database:
```sql
CREATE DATABASE `slimtest` CHARACTER SET utf8 COLLATE utf8_general_ci;
GRANT ALL ON `slimtest`.* TO `slimtest`@localhost IDENTIFIED BY 'slimtest';
FLUSH PRIVILEGES;

CREATE TABLE IF NOT EXISTS users (
    id INTEGER NOT NULL AUTO_INCREMENT,
    role VARCHAR(50) DEFAULT 'member',
    email VARCHAR(255) NOT NULL,
    password VARCHAR(255) NULL,
    display_name VARCHAR(255) NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    UNIQUE KEY unique_email (email)
) ENGINE=InnoDB AUTO_INCREMENT=0 DEFAULT CHARSET=utf8;
```

Here is a little bash gist to dump its structure:
```bash
DB_NAME=slimtest
DB_USER=slimtest
DB_PASS=slimtest

mysqldump \
  --add-drop-database \
  --no-data \
  -u"${DB_USER}" -p"${DB_PASS}" \
  --databases "${DB_NAME}"
```
