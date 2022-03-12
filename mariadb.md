Welcome to the mac wiki!
Mariadb

Brew install mariadb

 root 비밀번호 변경
 
set password for ‘root’@‘localhost’ = PASSWORD(‘password’);

접속

로컬서버에 접속
mysql -u root -p  

원격지에서 접속
mysql -h 호스트주소(192.x.x.x) -P 13306 -u root -p


데이터베이스변경하기

use database명; (ex:use mysql)

데이터베이스조회 
show databases;

데이터베이스 version 
select version();

테이블 list 조회
show tables;

데이터베이스 생성
create database study_db; 

한글사용을 위한 character set 설정
create database study_db default character set utf8; 

데이터베이스 삭제
drop database study_db;

User 조회
select host, user , password from mysql.user;

User 생성
create user ’developer’@‘%’ identified by ‘rhksgud’;

권한반영
flush privileges; 

Role 생성g

create role r_dba;

Create role r_devp WITH ADMIN {CURRENT_USER|CURRENT_ROLE|user|role};

GRANT ALL PRIVILEGES ON *.* TO r_dba;

GRANT SELECT , INSERT, UPDATE , DELETE ON ‘study_db’.* to r_devp;

Drop role
Drop role if exists r_dba;

Grant show study_db on *.* to r_dba;

create user dba@localhost identified by ‘rhksgud’;

create user ‘dba’@’%’ identified by ‘rhksgud’;

Create user developer@localhost identified via by ‘rhksgud’;

MariaDB [mysql]> grant insert,update,delete,select on study_db.* to r_devp;
Query OK, 0 rows affected (0.024 sec)

MariaDB [mysql]> grant r_devp to developer;
Query OK, 0 rows affected (0.022 sec)

MariaDB [mysql]> grant all on *.* to r_dba;
Query OK, 0 rows affected (0.022 sec)

MariaDB [mysql]> grant r_dba to dba;
Query OK, 0 rows affected (0.022 sec)
