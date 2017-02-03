表设计：

```
CREATE TABLE `cc_user` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `user_id` varchar(50) DEFAULT NULL,
  `nick` varchar(50) DEFAULT NULL,
  `avatar` varchar(500) DEFAULT NULL,
  `shop_id` bigint(20) DEFAULT NULL COMMENT '店铺id',
  `shop_name` varchar(500) DEFAULT NULL COMMENT '店铺名称',
  `access_token` varchar(100) DEFAULT NULL,
  `refresh_token` varchar(100) DEFAULT NULL,
  `login_time` datetime DEFAULT NULL,
  `creator` varchar(100) DEFAULT '' COMMENT '创建者',
  `modifier` varchar(100) DEFAULT '' COMMENT '修改者',
  `create_time` datetime NOT NULL DEFAULT '1971-01-01 00:00:00' COMMENT '创建时间',
  `modify_time` datetime NOT NULL DEFAULT '1971-01-01 00:00:00' COMMENT '修改时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_user_id` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

```
CREATE TABLE `cc_charge` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `user_id` varchar(50) DEFAULT NULL,
  `type` int(11) DEFAULT '1' COMMENT '计费类型',
  `total_count` int(11) DEFAULT '0' COMMENT '能够复制商品总数量',
  `expire_time` datetime NOT NULL COMMENT '过期时间',
  `creator` varchar(100) DEFAULT '' COMMENT '创建者',
  `modifier` varchar(100) DEFAULT '' COMMENT '修改者',
  `create_time` datetime NOT NULL DEFAULT '1971-01-01 00:00:00' COMMENT '创建时间',
  `modify_time` datetime NOT NULL DEFAULT '1971-01-01 00:00:00' COMMENT '修改时间',
  PRIMARY KEY (`id`),
  KEY `idx_charge_u` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

```
CREATE TABLE `cc_job` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `user_id` varchar(50) DEFAULT NULL,
  `url` text COMMENT '待复制所有商品url',
  `type` int(11) DEFAULT '1' COMMENT '复制类型, 1-淘宝, 2-天猫, 3-阿里巴巴, 4-京东',
  `status` int(11) DEFAULT '0' COMMENT '任务状态',
  `postage_id` bigint(20) DEFAULT NULL COMMENT '运费模板id',
  `image_folder` varchar(500) DEFAULT NULL COMMENT '图片目录',
  `cid` bigint(20) DEFAULT NULL COMMENT '商品分类id',
  `image_handle_type` int(11) DEFAULT '0' COMMENT '图片处理',
  `is_filter_goods` int(11) DEFAULT '0' COMMENT '是否过滤重复商品',
  `address` varchar(500) DEFAULT NULL COMMENT '商品所在地',
  `is_copy_mobile` int(11) DEFAULT '0' COMMENT '是否复制手机详情',
  `price_calc_expression` varchar(100) DEFAULT NULL COMMENT '价格计算方式',
  `is_auto_listing` int(11) DEFAULT '0' COMMENT '是否自动上下架',
  `is_filter_brand` int(11) DEFAULT '0' COMMENT '是否过滤品牌标题',
  `is_filter_goods_desc` int(11) DEFAULT '0' COMMENT '过滤描述中的商品',
  `is_add_origin_url` int(11) DEFAULT '0' COMMENT '是否在描述中加上原商品链接',
  `filter_title` varchar(500) DEFAULT NULL COMMENT 'json格式，过滤标题关键字列表',
  `filter_shop` varchar(500) DEFAULT NULL COMMENT 'json格式，过滤店铺列表',
  `is_set_goods_id_to_shop_code` int(11) DEFAULT '0' COMMENT '是否设置商品id为商家编码',
  `extend_desc` varchar(2000) DEFAULT NULL COMMENT '增加的商品描述',
  `title_conf` varchar(1000) DEFAULT NULL COMMENT 'json格式，商品标题前缀、后缀，替换关键字',
  `desc_conf` varchar(1000) DEFAULT NULL COMMENT 'json格式，商品描述替换规则',
  `creator` varchar(100) DEFAULT '' COMMENT '创建者',
  `modifier` varchar(100) DEFAULT '' COMMENT '修改者',
  `create_time` datetime NOT NULL DEFAULT '1971-01-01 00:00:00' COMMENT '创建时间',
  `modify_time` datetime NOT NULL DEFAULT '1971-01-01 00:00:00' COMMENT '修改时间',
  PRIMARY KEY (`id`),
  KEY `idx_job_u` (`user_id`),
  KEY `idx_job_t` (`create_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

```
CREATE TABLE `cc_task` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `job_id` bigint(20) DEFAULT NULL COMMENT '任务id',
  `user_id` varchar(50) DEFAULT NULL,
  `url` varchar(500) NOT NULL COMMENT '待复制的商品url',
  `status` int(11) NOT NULL DEFAULT '0' COMMENT '执行状态',
  `goods_id` bigint(20) DEFAULT NULL COMMENT '复制完成的商品id',
  `message` varchar(500) DEFAULT '' COMMENT '执行消息',
  `creator` varchar(100) DEFAULT '' COMMENT '创建者',
  `modifier` varchar(100) DEFAULT '' COMMENT '修改者',
  `create_time` datetime NOT NULL DEFAULT '1971-01-01 00:00:00' COMMENT '创建时间',
  `modify_time` datetime NOT NULL DEFAULT '1971-01-01 00:00:00' COMMENT '修改时间',
  PRIMARY KEY (`id`),
  KEY `idx_task_js` (`job_id`,`status`),
  KEY `idx_task_s` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
```
CREATE TABLE `cc_category` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `category_id` bigint(20) DEFAULT NULL COMMENT '分类Id',
  `category_name` varchar(100) DEFAULT NULL COMMENT '分类名称',
  `parent_category_id` bigint(20) DEFAULT NULL COMMENT '父级分类Id',
  `sort_order` int(11) DEFAULT NULL COMMENT '分类排序',
  `creator` varchar(100) DEFAULT '' COMMENT '创建者',
  `modifier` varchar(100) DEFAULT '' COMMENT '修改者',
  `create_time` datetime NOT NULL DEFAULT '1971-01-01 00:00:00' COMMENT '创建时间',
  `modify_time` datetime NOT NULL DEFAULT '1971-01-01 00:00:00' COMMENT '修改时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
```
create table cc_property (
    id bigint(20) NOT NULL AUTO_INCREMENT,
    category_id bigint DEFAULT 0 COMMENT '商品类型id',
    property_id bigint DEFAULT 0 COMMENT '属性id',
    property_name varchar(100) COMMENT '属性名称',
    property_value_id bigint DEFAULT 0 COMMENT '属性值Id',
    property_value varchar(100) COMMENT '属性值',
    property_value_alias varchar(200) COMMENT '属性值别名',
    parent_property_id bigint DEFAULT 0 COMMENT '父级属性Id',
    sort_order bigint DEFAULT 0 COMMENT '排列序号',
   `creator` varchar(100) DEFAULT '' COMMENT '创建者',
   `modifier` varchar(100) DEFAULT '' COMMENT '修改者',
   `create_time` datetime NOT NULL DEFAULT '1971-01-01 00:00:00' COMMENT '创建时间',
   `modify_time` datetime NOT NULL DEFAULT '1971-01-01 00:00:00' COMMENT '修改时间',
    PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```