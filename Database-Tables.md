# Database Tables
```
CREATE TABLE `member` (
  `id` long PRIMARY KEY AUTO_INCREMENT COMMENT '회원 번호',
  `name` varchar(255) NOT NULL COMMENT '회원 이름',
  `password` varchar(20) NOT NULL COMMENT '비밀번호',
  `sex` varchar(10) NOT NULL COMMENT '사용자 성별(0:남성, 1:여성)',
  `companyName` varchar(20) NOT NULL COMMENT '사업장 이름',
  `type_id` long NOT NULL COMMENT '업종',
  `location_id` long NOT NULL COMMENT '지역'
);

CREATE TABLE `companyType` (
  `id` long PRIMARY KEY AUTO_INCREMENT COMMENT '업종 번호',
  `type` varchar(255) NOT NULL COMMENT '업종'
);

CREATE TABLE `companyLocation` (
  `id` long PRIMARY KEY AUTO_INCREMENT COMMENT '지역 번호',
  `location` varchar(255) NOT NULL COMMENT '지역'
);

ALTER TABLE `member` ADD FOREIGN KEY (`type_id`) REFERENCES `companyType` (`id`);

ALTER TABLE `member` ADD FOREIGN KEY (`location_id`) REFERENCES `companyLocation` (`id`);
```
![image](https://user-images.githubusercontent.com/55127200/185048255-1628edbd-8fd6-4cd9-9cba-b43e47c0ff33.png)
