Rules Table
```
CREATE TABLE `rules` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT 'rule id',
  `types` tinyint(4) DEFAULT NULL COMMENT 'val types',
  `language` tinyint(4) DEFAULT NULL COMMENT 'dev language',
  `regex` varchar(512) DEFAULT NULL COMMENT 'regex pattern',
  `description` varchar(256) DEFAULT NULL COMMENT 'rule description',
  `created_at` datetime DEFAULT NULL COMMENT 'create time',
  `updated_at` datetime DEFAULT NULL COMMENT 'update time',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='vulnerabilities scan rules';
```