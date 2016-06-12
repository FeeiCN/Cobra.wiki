Rules
```
CREATE TABLE `rules` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT 'rule id',
  `vul_id` tinyint(4) DEFAULT NULL COMMENT 'vul id',
  `language` tinyint(4) DEFAULT NULL COMMENT 'dev language',
  `regex` varchar(512) DEFAULT NULL COMMENT 'perl regex pattern',
  `regex_confirm` varchar(512) DEFAULT NULL,
  `description` varchar(256) DEFAULT NULL COMMENT 'rule description',
  `repair` varchar(512) DEFAULT NULL,
  `level` tinyint(2) DEFAULT NULL,
  `status` tinyint(2) DEFAULT NULL,
  `created_at` datetime DEFAULT NULL COMMENT 'create time',
  `updated_at` datetime DEFAULT NULL COMMENT 'update time',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='vulnerabilities scan rules'
```

Results
```
CREATE TABLE `results` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT 'result id',
  `task_id` int(11) DEFAULT NULL COMMENT 'task id',
  `rule_id` int(11) DEFAULT NULL COMMENT 'rule id',
  `file` varchar(512) DEFAULT NULL COMMENT 'file path',
  `line` int(11) DEFAULT NULL COMMENT 'line number',
  `code` varchar(512) DEFAULT NULL COMMENT 'code',
  `created_at` datetime DEFAULT NULL COMMENT 'create time',
  `updated_at` datetime DEFAULT NULL COMMENT 'update time',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='vulnerabilities scan results'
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
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(52) DEFAULT NULL,
  `description` varchar(256) DEFAULT NULL,
  `repair` varchar(512) DEFAULT NULL,
  `created_at` datetime DEFAULT NULL,
  `updated_at` datetime DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

Whitelist
```
CREATE TABLE `whitelist` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `project_id` int(11) DEFAULT NULL,
  `rule_id` int(11) DEFAULT NULL,
  `path` varchar(256) DEFAULT NULL,
  `reason` varchar(56) DEFAULT NULL,
  `status` tinyint(2) DEFAULT NULL,
  `created_at` datetime DEFAULT NULL,
  `updated_at` datetime DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

Projects
```
CREATE TABLE `projects` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'project id',
  `repository` varchar(512) NOT NULL DEFAULT '' COMMENT 'repository',
  `name` varchar(50) NOT NULL DEFAULT '',
  `author` varchar(50) DEFAULT NULL,
  `remark` varchar(512) DEFAULT NULL,
  `last_scan` datetime DEFAULT NULL,
  `created_at` datetime DEFAULT NULL,
  `updated_at` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `repository` (`repository`(255))
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

Tasks
```
CREATE TABLE `tasks` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `target` varchar(255) DEFAULT NULL COMMENT 'git/svn/file/compress file/directory etc.',
  `branch` varchar(64) DEFAULT NULL,
  `scan_way` smallint(6) NOT NULL,
  `new_version` varchar(40) DEFAULT NULL,
  `old_version` varchar(40) DEFAULT NULL,
  `time_consume` int(11) DEFAULT NULL,
  `time_start` int(11) DEFAULT NULL,
  `time_end` int(11) DEFAULT NULL,
  `file_count` int(11) DEFAULT NULL,
  `code_number` int(11) DEFAULT NULL,
  `status` tinyint(4) DEFAULT NULL COMMENT '0:init/1:scanning/2:done',
  `created_at` datetime DEFAULT NULL,
  `updated_at` datetime DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

Languages
```
CREATE TABLE `languages` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `language` varchar(11) DEFAULT NULL,
  `extensions` varchar(128) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `language` (`language`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

Auth
```
CREATE TABLE `auth` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(52) DEFAULT NULL,
  `key` varchar(256) DEFAULT NULL,
  `status` tinyint(2) DEFAULT NULL,
  `created_at` datetime DEFAULT NULL,
  `updated_at` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `key` (`key`(255))
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

User
```
CREATE TABLE `user` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `username` varchar(64) DEFAULT NULL,
  `password` varchar(256) DEFAULT NULL,
  `role` tinyint(2) DEFAULT NULL,
  `last_login_time` datetime DEFAULT NULL,
  `last_login_ip` varchar(16) DEFAULT NULL,
  `created_at` datetime DEFAULT NULL,
  `updated_at` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `username` (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```