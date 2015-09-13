#数据库


##表总览  
 evchar\_user 用户基本信息表  
 evchar\_user\_account 用户账户信息表（充值余额、积分）  
 evchar\_user\_car 用户车辆信息表  
 evchar\_payment\_order 用户充值余额订单表  
 evchar\_order 用户充电订单表  
 evchar\_order\_record 用户充电订单记录表（三种类型：余额支付、积分抵扣、优惠券）  

###evchar用户信息
- 用户信息表：


> 

	 CREATE TABLE `evchar_user` (
	  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT '用户唯一标识',
	  `token` tinyint(8) NOT NULL DEFAULT '0' COMMENT '用户类型 假设8bit分别为a1a2a3a4a5a6a7a8: a8=1用户,a7=1桩主,a6=1电桩安装师傅,a5=1系统管理员',
	  `wechat_id` varchar(127) DEFAULT NULL COMMENT '微信id',
	  `nick_name` varchar(127) DEFAULT NULL COMMENT '用户昵称',
	  `head_img_url` varchar(512) DEFAULT NULL COMMENT '微信头像url',
	  `mobile` varchar(127) DEFAULT NULL COMMENT '手机号',
	  `mac_id` varchar(127) DEFAULT NULL COMMENT '用户首次注册时的设备mac地址',
	  `create_time` datetime NOT NULL COMMENT '更新时间',
	  `update_time` datetime NOT NULL COMMENT '更新时间',
	  PRIMARY KEY (`id`),
	  UNIQUE KEY `nick_name` (`nick_name`)
	) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='用户';



- 用户账户表

>

	CREATE TABLE `evchar_user_account` (
	  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT '自增id',
	  `user_id` bigint(20) unsigned NOT NULL COMMENT '用户id',
	  `balance` bigint(20) NOT NULL DEFAULT '0' COMMENT '账户余额',
	  `point` bigint(20) NOT NULL COMMENT '积分',
	  `create_time` datetime NOT NULL COMMENT '账号创建时间',
	  `update_time` datetime NOT NULL COMMENT '更新时间',
	  `version` int(11) NOT NULL COMMENT '乐观锁版本',
	  PRIMARY KEY (`id`)
	) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='用户账户';

- 用户车信息


>

	CREATE TABLE `evchar_user_car` (
	  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT '自增id',
	  `user_id` bigint(20) NOT NULL COMMENT '用户id',
	  `brand` varchar(255) DEFAULT NULL COMMENT '车品牌',
	  `type` varchar(255) DEFAULT NULL COMMENT '车型号',
	  `car_no` varchar(255) DEFAULT NULL COMMENT '车牌号',
	  `create_time` datetime NOT NULL COMMENT '生成时间',
	  `update_time` datetime NOT NULL COMMENT '更新时间',
	  PRIMARY KEY (`id`)
	) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='用户车信息';


###evchar充值相关

- 余额充值订单 

>
	
	CREATE TABLE `evchar_payment_order` (
	  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT '充值订单id',
	  `pay_id` varchar(255) DEFAULT NULL COMMENT '支付平台支付单号，如微信平台的微信支付单号',
	  `user_id` bigint(20) unsigned NOT NULL COMMENT '用户id',
	  `mac_id` varchar(127) DEFAULT NULL COMMENT '用户支付时的设备mac地址',
	  `status` tinyint(4) NOT NULL COMMENT '支付订单状态',
	  `pay_time` datetime DEFAULT NULL COMMENT '支付平台返回的用户支付的时间',
	  `create_time` datetime NOT NULL COMMENT '支付凭据生成时间',
	  `update_time` datetime NOT NULL COMMENT '更新时间',
	  `version` int(11) NOT NULL COMMENT '乐观锁版本控制',
	  PRIMARY KEY (`id`)
	) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='余额充值订单';

###充电相关

- 充电订单

>
	
	CREATE TABLE `evchar_order` (
	  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT '订单id',
	  `user_id` bigint(20) NOT NULL COMMENT '用户id',
	  `mac_id` varchar(127) DEFAULT NULL COMMENT '用户支付时的设备mac地址',
	  `device_id` bigint(20) NOT NULL COMMENT '设备id',
	  `status` tinyint(4) NOT NULL COMMENT '支付订单状态',
	  `total_price` bigint(20) NOT NULL COMMENT '总价格,单位：分',
	  `create_time` datetime NOT NULL COMMENT '创建时间',
	  `update_time` datetime NOT NULL COMMENT '更新时间',
	  `version` int(11) NOT NULL COMMENT '乐观锁版本',
	  PRIMARY KEY (`id`)
	) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='充电订单';

- 充电订单明细

>
	
	CREATE TABLE `evchar_order_record` (
	  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT '订单记录id',
	  `user_id` bigint(20) unsigned NOT NULL COMMENT '用户id ',
	  `order_id` bigint(20) NOT NULL COMMENT '所属订单id',
	  `type` tinyint(8) NOT NULL COMMENT '支付类型：1.余额支付 ，2.积分支付，3.优惠券抵扣',
	  `value` bigint(20) NOT NULL COMMENT '消费金额  单位： 1.余额支付 （分），2.积分支付（个），3.优惠券抵扣（分）',
	  `coupon_id` bigint(20) DEFAULT NULL COMMENT 'type=3时 优惠券id',
	  `create_time` datetime NOT NULL COMMENT '创建时间',
	  `update_time` datetime NOT NULL COMMENT '更新时间',
	  `version` int(11) NOT NULL COMMENT '乐观锁版本',
	  PRIMARY KEY (`id`)
	) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='充电订单记录';


###设备相关

- 设备表

>  

	CREATE TABLE evchar.evchar_device (
	  id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '仅用做自增主键',
	  owner bigint(20) DEFAULT NULL COMMENT '设备用户',
	  sn varchar(255) NOT NULL COMMENT '设备识别码，用于协议、硬件和展示，需要索引',
	  model bigint(20) NOT NULL COMMENT '型号，见型号表',
	  peripheral varchar(255) DEFAULT NULL COMMENT '其他硬件配置，考虑同型号可能有带有不同外设的版本',
	  city bigint(20) DEFAULT NULL COMMENT '城市，另需要一张城市数据表，需要索引',
	  longitude varchar(255) DEFAULT NULL COMMENT '经度,用于地图展示',
	  latitude varchar(255) DEFAULT NULL COMMENT '纬度,用于地图展示',
	  address varchar(255) DEFAULT NULL COMMENT '地址描述',
	  ip varchar(255) DEFAULT NULL COMMENT '设备IP',
	  server_ip varchar(255) DEFAULT NULL COMMENT '服务器IP',
	  server_port varchar(255) DEFAULT NULL COMMENT '服务器端口',
	  pic varchar(255) NOT NULL COMMENT '相对路径，如果多张图片，直接存文件夹路径，程序中应有一默认路径',
	  battery int(11) NOT NULL COMMENT '电量，百分比',
	  status varchar(255) NOT NULL COMMENT '工作状态',
	  PRIMARY KEY (id)
	)
	ENGINE = INNODB
	AUTO_INCREMENT = 1
	CHARACTER SET utf8
	COLLATE utf8_general_ci
	COMMENT = '设备表';

- 车型表

>

	CREATE TABLE evchar.evchar_car_model (
	  id bigint(20) NOT NULL COMMENT '仅用于自增主键',
	  name varchar(50) NOT NULL COMMENT '名称',
	  brand varchar(255) NOT NULL COMMENT '品牌',
	  model varchar(255) NOT NULL COMMENT '型号',
	  PRIMARY KEY (id)
	)
	ENGINE = INNODB
	CHARACTER SET utf8
	COLLATE utf8_general_ci
	COMMENT = '车型表';

- 车型和设备匹配表

>

	CREATE TABLE evchar.evchar_car_device_match (
	  id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '自增主键',
	  car_model bigint(20) NOT NULL,
	  device_model bigint(20) NOT NULL,
	  PRIMARY KEY (id)
	)
	ENGINE = INNODB
	AUTO_INCREMENT = 1
	CHARACTER SET utf8
	COLLATE utf8_general_ci
	COMMENT = '车型和设备型号匹配表';

- 设备型号表

>

	CREATE TABLE evchar.evchar_device_model (
	  id bigint(20) DEFAULT NULL COMMENT '仅用做自增主键',
	  name varchar(255) NOT NULL COMMENT '名称，用于展示',
	  code varchar(255) NOT NULL COMMENT '编码，用于协议和硬件'
	)
	ENGINE = INNODB
	CHARACTER SET utf8
	COLLATE utf8_general_ci
	COMMENT = '设备型号表';COMMENT = '设备型号表';