## Table Flow
![](https://raw.githubusercontent.com/wufeifei/cobra/master/doc/TABLE_FLOW.jpg)

Auth
```
CREATE TABLE `auth` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(52) NOT NULL,
  `key` varchar(256) NOT NULL,
  `status` tinyint(4) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` datetime NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```
Ext
```
CREATE TABLE `ext` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `task_id` int(11) DEFAULT NULL,
  `ext` varchar(32) DEFAULT NULL,
  `amount` int(11) DEFAULT NULL,
  `created_at` datetime DEFAULT NULL,
  `updated_at` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `task_id` (`task_id`,`ext`),
  KEY `ix_ext_task_id` (`task_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

Languages
```
CREATE TABLE `languages` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `language` varchar(11) NOT NULL,
  `extensions` varchar(128) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `ix_languages_language` (`language`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

Projects
```
CREATE TABLE `projects` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `repository` varchar(512) NOT NULL,
  `name` varchar(50) NOT NULL,
  `author` varchar(50) NOT NULL,
  `remark` varchar(512) NOT NULL DEFAULT '',
  `last_scan` datetime NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` datetime NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8mb4;
```

Results
```
CREATE TABLE `results` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `task_id` int(11) NOT NULL,
  `rule_id` int(11) NOT NULL,
  `file` varchar(512) NOT NULL,
  `line` int(11) NOT NULL,
  `code` varchar(512) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` datetime NOT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_task_id_rule_id` (`task_id`,`rule_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

Rules
```
CREATE TABLE `rules` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `vul_id` tinyint(4) DEFAULT NULL,
  `language` tinyint(4) DEFAULT NULL,
  `regex` varchar(512) NOT NULL,
  `regex_confirm` varchar(512) NOT NULL,
  `description` varchar(256) NOT NULL,
  `repair` varchar(512) NOT NULL,
  `status` tinyint(2) NOT NULL,
  `level` tinyint(2) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` datetime NOT NULL,
  PRIMARY KEY (`id`),
  KEY `ix_rules_vul_id` (`vul_id`),
  KEY `ix_rules_language` (`language`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

Tasks
```
CREATE TABLE `tasks` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `target` varchar(255) NOT NULL,
  `branch` varchar(64) NOT NULL,
  `scan_way` smallint(6) NOT NULL,
  `new_version` varchar(40) NOT NULL,
  `old_version` varchar(40) NOT NULL,
  `time_consume` int(11) NOT NULL,
  `time_start` int(11) NOT NULL,
  `time_end` int(11) NOT NULL,
  `file_count` int(11) NOT NULL,
  `code_number` int(11) NOT NULL,
  `status` tinyint(4) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` datetime NOT NULL,
  PRIMARY KEY (`id`),
  KEY `ix_tasks_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

User
```
CREATE TABLE `user` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(64) NOT NULL,
  `password` varchar(256) NOT NULL,
  `role` tinyint(2) NOT NULL,
  `last_login_time` datetime NOT NULL,
  `last_login_ip` varchar(16) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` datetime NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `username` (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

Vuls
```
CREATE TABLE `vuls` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(56) NOT NULL,
  `description` varchar(512) NOT NULL,
  `repair` varchar(512) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` datetime NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

Whitelist
```
CREATE TABLE `whitelist` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `project_id` int(11) NOT NULL,
  `rule_id` int(11) NOT NULL,
  `path` varchar(512) NOT NULL,
  `reason` varchar(512) NOT NULL,
  `status` tinyint(4) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` datetime NOT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_project_id_rule_id` (`project_id`,`rule_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```