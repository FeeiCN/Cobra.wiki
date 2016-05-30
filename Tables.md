Rules
```
CREATE TABLE `rules` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT 'rule id',
  `vul_id` tinyint(4) DEFAULT NULL COMMENT 'vul id',
  `language` tinyint(4) DEFAULT NULL COMMENT 'dev language',
  `regex` varchar(512) DEFAULT NULL COMMENT 'perl regex pattern',
  `description` varchar(256) DEFAULT NULL COMMENT 'rule description',
  `created_at` datetime DEFAULT NULL COMMENT 'create time',
  `updated_at` datetime DEFAULT NULL COMMENT 'update time',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='vulnerabilities scan rules';

# INSERT INTO `rules` (`id`, `vul_id`, `language`, `regex`, `description`, `repair`) VALUES (1, 1, 'PHP', "\\\"\\ *(S|s)(E|e)(L|l)(E|e)(C|c)(T|t)[^\"]*\"\\ *\\.\\ *\\w[^.]*\\.\\ *\\\"", 'SQL Injection', '2016-05-25 17:35:50', '2016-05-25 17:35:50');
```

Results
```
CREATE TABLE `results` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT 'result id',
  `scan_id` int(11) DEFAULT NULL COMMENT 'scan id',
  `rule_id` int(11) DEFAULT NULL COMMENT 'rule id',
  `file` varchar(512) DEFAULT NULL COMMENT 'file path',
  `line` int(11) DEFAULT NULL COMMENT 'line number',
  `code` varchar(512) DEFAULT NULL COMMENT 'code',
  `created_at` datetime DEFAULT NULL COMMENT 'create time',
  `updated_at` datetime DEFAULT NULL COMMENT 'update time',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='vulnerabilities scan results';
```

Scans
```
CREATE TABLE `scans` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT 'scan id',
  `project_id` int(11) DEFAULT NULL COMMENT 'project id',
  `files` int(11) DEFAULT NULL COMMENT 'scan files',
  `statistic` varchar(512) DEFAULT NULL COMMENT 'statistic',
  `remark` varchar(128) DEFAULT NULL COMMENT 'remark',
  `created_at` datetime DEFAULT NULL COMMENT 'create time',
  `updated_at` datetime DEFAULT NULL COMMENT 'update time',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='scans';
```

Vuls
```
CREATE TABLE `vuls` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT 'scan id',
  `name` varchar(56) DEFAULT NULL COMMENT 'vulnerability name',
  `description` varchar(512) DEFAULT NULL COMMENT 'vulnerability description',
  `created_at` datetime DEFAULT NULL COMMENT 'create time',
  `updated_at` datetime DEFAULT NULL COMMENT 'update time',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='vulnerabilities';

# INSERT INTO `vuls` (`id`, `name`, `description`, `repair`) VALUES (1, 'SQL Injection', 'SQL Injection', '2016-05-25 17:35:50', '2016-05-25 17:35:50');
```

Whitelist
```
CREATE TABLE `whitelist` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT 'whitelist id',
  `project_id` int(11) DEFAULT NULL COMMENT 'project id',
  `rule_id` int(11) DEFAULT NULL COMMENT 'rule id',
  `file` varchar(512) DEFAULT NULL COMMENT 'file path',
  `reason` varchar(512) DEFAULT NULL COMMENT 'whitelist reason',
  `created_at` datetime DEFAULT NULL COMMENT 'create time',
  `updated_at` datetime DEFAULT NULL COMMENT 'update time',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='whitelist';
```

Projects
```
CREATE TABLE `projects` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT 'project id',
  `name` varchar(128) DEFAULT NULL COMMENT 'project name',
  `repo_type` tinyint(2) NOT NULL COMMENT 'repository type: 1git/2svn'
  `repository` varchar(256) DEFAULT NULL COMMENT 'repository url',
  `branch` varchar(128) DEFAULT NULL COMMENT 'branch',
  `username` varchat(128) DEFAULT NULL COMMENT 'username',
  `password` varchar(128) DEFAULT NULL COMMENT 'password',
  `scan_at` datetime DEFAULT NULL COMMENT 'last scan time',
  `created_at` datetime DEFAULT NULL COMMENT 'create time',
  `updated_at` datetime DEFAULT NULL COMMENT 'update time',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='projects';
```

cobra_task_info
```
CREATE TABLE `cobra_task_info` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `task_type` int(11) NOT NULL,
  `create_time` int(11) NOT NULL,
  `filename` varchar(255) DEFAULT NULL,
  `level` smallint(6) NOT NULL,
  `new_version` varchar(40) DEFAULT NULL,
  `old_version` varchar(40) DEFAULT NULL,
  `password` varchar(255) DEFAULT NULL,
  `scan_type` smallint(6) NOT NULL,
  `scan_way` smallint(6) NOT NULL,
  `url` varchar(255) DEFAULT NULL,
  `username` varchar(255) DEFAULT NULL,
  `branch` varchar(64) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

languages
```
CREATE TABLE `languages` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `language` varchar(32) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```