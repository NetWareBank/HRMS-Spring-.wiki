# ****# DATABASE DESIGN ****

SET FOREIGN_KEY_CHECKS=0;

-- ----------------------------
-- Table structure for applicant
-- ----------------------------
DROP TABLE IF EXISTS `applicant`;
CREATE TABLE `applicant` (
  `appid` int(11) unsigned zerofill NOT NULL AUTO_INCREMENT,
  `name` varchar(100) NOT NULL,
  `email` varchar(100) NOT NULL,
  `totex` varchar(20) NOT NULL,
  `jdesc` varchar(5000) NOT NULL,
  `phno` decimal(10,0) NOT NULL,
  `applyfor` int(10) NOT NULL,
  PRIMARY KEY (`appid`),
  KEY `JBF` (`applyfor`),
  CONSTRAINT `JBF` FOREIGN KEY (`applyfor`) REFERENCES `jobbench` (`jobid`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB AUTO_INCREMENT=15 DEFAULT CHARSET=latin1;

-- ----------------------------
-- Table structure for attendence
-- ----------------------------
DROP TABLE IF EXISTS `attendence`;
CREATE TABLE `attendence` (
  `ATID` int(11) NOT NULL AUTO_INCREMENT,
  `EID` int(11) DEFAULT NULL,
  `IN` varchar(255) DEFAULT NULL,
  `OUT` varchar(255) DEFAULT NULL,
  `VARIFY` varchar(255) DEFAULT NULL,
  `LATE` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`ATID`),
  KEY `EMP` (`EID`),
  CONSTRAINT `EMP` FOREIGN KEY (`EID`) REFERENCES `emp` (`EMPID`) ON DELETE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- ----------------------------
-- Table structure for dept
-- ----------------------------
DROP TABLE IF EXISTS `dept`;
CREATE TABLE `dept` (
  `DEPTID` int(11) NOT NULL AUTO_INCREMENT,
  `DEPTNAME` varchar(100) DEFAULT NULL,
  `DESCRIPTION` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`DEPTID`),
  KEY `DEPTNAME` (`DEPTNAME`)
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=latin1;

-- ----------------------------
-- Table structure for developer_tab
-- ----------------------------
DROP TABLE IF EXISTS `developer_tab`;
CREATE TABLE `developer_tab` (
  `devid` int(11) NOT NULL AUTO_INCREMENT,
  `prefix` varchar(255) DEFAULT NULL,
  `name` varchar(255) DEFAULT NULL,
  `joining_date` date NOT NULL,
  `log_id` int(11) NOT NULL,
  `total_issue_Solv` int(11) DEFAULT NULL,
  `lv_date` time DEFAULT NULL,
  `sal` varchar(255) DEFAULT NULL,
  `Domain` varchar(255) NOT NULL,
  PRIMARY KEY (`devid`),
  KEY `Login_f` (`log_id`),
  CONSTRAINT `Login_f` FOREIGN KEY (`log_id`) REFERENCES `logintab` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- ----------------------------
-- Table structure for emp
-- ----------------------------
DROP TABLE IF EXISTS `emp`;
CREATE TABLE `emp` (
  `EMPID` int(11) NOT NULL AUTO_INCREMENT,
  `EMPNAME` varchar(100) DEFAULT NULL,
  `ADDRESS` varchar(255) DEFAULT NULL,
  `EMAIL` varchar(255) DEFAULT NULL,
  `MOBNO` int(10) DEFAULT NULL,
  `DEPTNAME` varchar(50) DEFAULT NULL,
  `UID` varchar(50) NOT NULL,
  `DEPTID` int(11) DEFAULT NULL,
  PRIMARY KEY (`EMPID`),
  KEY `DEPTF` (`DEPTNAME`),
  KEY `DEPTF2` (`DEPTID`),
  KEY `LOGIN` (`UID`),
  CONSTRAINT `DEPTF` FOREIGN KEY (`DEPTNAME`) REFERENCES `dept` (`DEPTNAME`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  CONSTRAINT `DEPTF2` FOREIGN KEY (`DEPTID`) REFERENCES `dept` (`DEPTID`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  CONSTRAINT `LOGIN` FOREIGN KEY (`UID`) REFERENCES `logintab` (`uid`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- ----------------------------
-- Table structure for empexptab
-- ----------------------------
DROP TABLE IF EXISTS `empexptab`;
CREATE TABLE `empexptab` (
  `ID` int(11) NOT NULL AUTO_INCREMENT,
  `EID` int(11) NOT NULL,
  `TOTAL EXP` decimal(20,0) NOT NULL,
  `QUALIFICATION` varchar(30) NOT NULL,
  PRIMARY KEY (`ID`),
  KEY `EMPF` (`EID`),
  CONSTRAINT `EMPF` FOREIGN KEY (`EID`) REFERENCES `emp` (`EMPID`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- ----------------------------
-- Table structure for jobbench
-- ----------------------------
DROP TABLE IF EXISTS `jobbench`;
CREATE TABLE `jobbench` (
  `jobid` int(11) NOT NULL AUTO_INCREMENT,
  `jname` varchar(30) DEFAULT NULL,
  `jdesc` varchar(255) NOT NULL,
  `status` varchar(30) DEFAULT NULL,
  PRIMARY KEY (`jobid`)
) ENGINE=InnoDB AUTO_INCREMENT=22 DEFAULT CHARSET=latin1;

-- ----------------------------
-- Table structure for logintab
-- ----------------------------
DROP TABLE IF EXISTS `logintab`;
CREATE TABLE `logintab` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `uid` varchar(50) DEFAULT NULL,
  `status` varchar(50) DEFAULT NULL,
  `level` varchar(50) DEFAULT NULL,
  `pass` varchar(100) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uid` (`uid`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=latin1;

-- ----------------------------
-- Table structure for order_dtl
-- ----------------------------
DROP TABLE IF EXISTS `order_dtl`;
CREATE TABLE `order_dtl` (
  `oid` int(11) NOT NULL AUTO_INCREMENT,
  `prefix` varchar(10) DEFAULT NULL,
  `mrk_per_id` int(11) NOT NULL,
  `name` varchar(10) NOT NULL,
  `dist` varchar(10) DEFAULT NULL,
  `block` varchar(30) DEFAULT NULL,
  `socity` varchar(100) DEFAULT NULL,
  `date` date DEFAULT NULL,
  `report` varchar(900) DEFAULT NULL,
  `oerder` varchar(10) DEFAULT NULL,
  `install` varchar(20) DEFAULT NULL,
  `ins_date` date DEFAULT NULL,
  `Remark` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`oid`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- ----------------------------
-- Table structure for state_table
-- ----------------------------
DROP TABLE IF EXISTS `state_table`;
CREATE TABLE `state_table` (
  `state_id` int(11) NOT NULL,
  `state_name` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`state_id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- ----------------------------
-- Table structure for sys_issue_dtl
-- ----------------------------
DROP TABLE IF EXISTS `sys_issue_dtl`;
CREATE TABLE `sys_issue_dtl` (
  `issu_id` int(11) NOT NULL,
  `dtls` varchar(255) DEFAULT NULL,
  `socity` varchar(255) DEFAULT NULL,
  `date` date DEFAULT NULL,
  `ex_solv_dt` date DEFAULT NULL,
  `issid` int(11) DEFAULT NULL,
  `is_new_or` varchar(255) NOT NULL,
  `oid` int(11) DEFAULT NULL,
  PRIMARY KEY (`issu_id`),
  KEY `Issue_FK` (`issid`),
  KEY `Order_Issue` (`oid`),
  CONSTRAINT `Issue_FK` FOREIGN KEY (`issid`) REFERENCES `sys_issue_master` (`iss_id`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `Order_Issue` FOREIGN KEY (`oid`) REFERENCES `order_dtl` (`oid`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- ----------------------------
-- Table structure for sys_issue_master
-- ----------------------------
DROP TABLE IF EXISTS `sys_issue_master`;
CREATE TABLE `sys_issue_master` (
  `iss_id` int(11) NOT NULL,
  `iss_status` varchar(255) DEFAULT NULL,
  `dev_id` int(11) DEFAULT NULL,
  PRIMARY KEY (`iss_id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
