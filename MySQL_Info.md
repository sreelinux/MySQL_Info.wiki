LOAD DATA LOCAL INFILE '20180104-hourly_clientsummary.csv' INTO TABLE rms_stg_live.invoice_clientsummary FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n';

125.16.231.74 & 111.93.138.174
185.122.206.72 - CITRIX
112.133.215.81 (Palakkad Gateway)
185.122.206.69 -  CITRIX GATEWAY IP
THIS MUCH MAIN TSN IP
one more ip from Palakkad is there 
111.93.105.46
Issue: MySQL connection error – Host ” is blocked because of many connection errors; unblock with ‘mysqladmin flush-hosts’
[sreenivas@lnxdbsrv01 ~]$ mysqladmin -P 3308 -pstEza4esesudA6Us -u root -S /var/lib/mysqllive/mysqllive.sock flush-hosts
Warning: Using a password on the command line interface can be insecure.

[sreenivas@lnxweb02 ~]$ mysql -h 72.28.118.59 -pSree@advaitam -u sreenivas
[sreenivas@kayakosrv02 ~]$ mysqldump -pwregeswEdeq3crEG -u root --database kayako_fusion > kayako_fusion_171201.sql
mysql> select user,host,authentication_string from mysql.user;
INSERT INTO rms.cdrdetails SELECT * from rms_faildata_pull.cdrdetails;
CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';
create user 'developers'@'125.16.231.74' identified by 'developers@123$';
GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';
FLUSH PRIVILEGES;
SET SQL_SAFE_UPDATES = 0;
SET FOREIGN_KEY_CHECKS=0;
DROP USER 'teleboss'@'';
update user set password=PASSWORD('developers123$') where User='developers';
SHOW GRANTS FOR 'root'@'localhost';
GRANT EXECUTE ON PROCEDURE rms_test.`StatsStoredProcedure` TO 'rmstest'@'72.28.118.59';
flush privileges;
GRANT SELECT ON `mysql`.`proc` TO 'rmstest'@'72.28.118.59';
SELECT count(ServerID),Date,Date2 FROM rms.server_log group by Date order by logid desc;
select count(*) FROM rms.cdrdetails where Servertype=1 and StartDatetime>='2015-11-13 20:00:00' and StartDatetime<'2015-11-13 21:00:00';
select count(*) FROM rms.clientsummary where Servertype=1 and StartDatetime>='2015-11-13 20:00:00' and StartDatetime<'2015-11-13 21:00:00';
select * from rms.server_log where  date>='2015-11-04 12:00:00' and date<'2015-11-04 16:00:00' and ServerID=11;
select * from rms.server_log  where date= '2015-11-13 20:00:00' and ServerID=1;
mysqldump -h $host --no-data --routines -p$password -u $username $database > $bkptime-$database-Schema_only.sql
mysqldump -h 185.122.206.76 -u datadump -psP85etheSPUv -P 3312 -S /var/lib/mysql_rmslive/mysql_rmslive.sock -p --no-create-db --no-create-info rms cdrdetails --where="StartDatetime>='2017-04-06 00:00:00' and StartDatetime<'2017-04-06 01:00:00' and servertype=5"> /FTP_Backup/Projects/rms/DB_Backups/Daily/2017-03/serverid_1/2017-04-06/cdrdetails.sql
[sreenivas@psesup ~]$ mysqldump -u root -pSwEwur2QEfyUrVuV --no-data server_info > /home/sreenivas/server_info_struct.sql
mysql> LOAD DATA LOCAL INFILE '/home/sreenivas/201709080926405385.csv' INTO TABLE gbdcdr.mm_ratedfullcdr_2223 FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n';
create table rms.temprealclientsummary21 as select * from rms.clientsummary where 1=2;
SELECT table_schema "DB Name", Round(Sum(data_length + index_length) / 1024 / 1024, 1) "DB Size in MB" FROM information_schema.tables GROUP BY table_schema;
SELECT table_schema "DB Name", Round(Sum(data_length + index_length) / 1024 / 1024, 1) "DB Size in MB" FROM information_schema.tables where table_schema='rms';
SELECT table_schema "Data Base Name", Round(sum( data_length + index_length ) / 1024 / 1024 / 1024, 2) "Data Base Size in GB", Round(sum( data_free )/ 1024 / 1024, 2) "Free Space in GB" FROM information_schema.TABLES where table_schema='rms_dev' ;
elect distinct StartDatetime,EndDateTime from rms_15mins.clientsummary ;
select distinct StartDatetime,EndDateTime from rms.cdrdetails;
select distinct StartDatetime,EndDateTime from rms.clientsummary where StartDatetime>='2015-11-07 20:00:00' and StartDatetime<'2015-11-08 23:00:00' and servertype=1 order by StartDatetime;
select distinct StartDatetime,EndDateTime from rms.cdrdetails where StartDatetime>='2015-11-05 20:00:00' and StartDatetime<'2015-11-06 23:00:00' and servertype=1 order by StartDatetime;
mysql> grant all on genband_activecalls.* to 'gbacl'@'localhost';
mysql> show create table cdr_genband_22;  (table structure)
MariaDB [aromasup_staff]> select * from hosts where host_id='iTel-Ray6'\G;
mysql> select username,name,ownership,approachable,work_knowledge,communication_skills,helpfulness from ranking where name='Sreenivasulu N' and date>='2016-06-01' and date<'2016-06-30';

select sum(TotalMinutes) from rms.clientsummary where Servertype=1 and StartDatetime>='2015-11-08 00:00:00' and StartDatetime<'2015-11-10 00:00:00';
select min(StartDatetime),max(EndDateTime) from rms25.cdrdetails;
insert into rms_test.cdrdetails select * FROM  rms25.cdrdetails where StartDatetime>='2015-11-05 00:00:00' and StartDatetime<'2015-11-09 00:00:00';
insert into rms_test.clientsummary select * FROM  rms25.clientsummary where StartDatetime>='2015-11-06 00:00:00' and StartDatetime<'2015-11-07 00:00:00';
UPDATE `rms`.`server_details` SET `ExecutionTime`='2016-02-10 01:40:00' WHERE `ServerID`='21';
UPDATE mysql.user SET Password=PASSWORD('ITtedN@ssv') WHERE USER='pse';
UPDATE mysql.host SET Password=PASSWORD('ITtedN@ssv') WHERE USER='pse';
UPDATE mysql.tables_priv SET Password=PASSWORD('ITtedN@ssv') WHERE USER='pse';
1) ALTER TABLE cdrdetails DROP PRIMARY KEY;
2) ALTER TABLE cdrdetails MODIFY Id INT NOT NULL AUTO_INCREMENT;
3) ALTER TABLE cdrdetails ADD PRIMARY KEY(Id,StartDatetime);
4) alter table cdrdetails PARTITION BY RANGE( TO_DAYS(StartDatetime) )  (
 PARTITION from20160205 VALUES LESS THAN (TO_DAYS('2016-02-06 00:00:00')),
 PARTITION from20160204 VALUES LESS THAN (TO_DAYS('2016-02-05 00:00:00')),
 PARTITION from20160206 VALUES LESS THAN (TO_DAYS('2016-02-07 00:00:00')),
 PARTITION from20160207 VALUES LESS THAN (TO_DAYS('2016-02-08 00:00:00')),
 
PARTITION future VALUES LESS THAN (MAXVALUE) 
 ); 
5) EXPLAIN PARTITIONS SELECT * FROM rms.cdrdetails;
select table_name, table_rows, round(((data_length+index_length)/1024/1024/1024),2) "Data Base Size in GB" from information_schema.tables where table_schema='rms' and table_name='hourly_clientsummary';
 
[root@vmpsedemo01 ~]# mysqldbcompare --server1=dbsyncsrc:dbsyncsrc@72.28.118.59 --server2=root:mysqlsyncdest@127.0.0.1:3307:/var/lib/mysql_syncdest/mysql_syncdest.sock  dbsync_src:dbsync_dest01 --changes-for=server2 --run-all-tests --difftype=sq
mysqldbcopy --source=root:vuG7huyuWaButhAm@localhost --destination=dbsyncsrc:dbsyncsrc@localhost:3307:/var/lib/mysql_syncdest/mysql_syncdest.sock  dbsync_src:dbsync_dest  
mysqldbcopy --source=dbsyncsrc:dbsyncsrc@72.28.118.59  --exclude=sales_info --exclude=cdrdetailssummary_status --destination=root:mysqlsyncdest@localhost:3307:/var/lib/mysql_syncdest/mysql_syncdest.sock  dbsync_src:dbsync_term
INSERT INTO rms.cdrdetails (GatewayName,RegionCode,ASR,ACD,PDD,SuccessfulCall,FailedCall,TotalMinutes,AmountPay,AmountReceive,Margin,CreatedOn,TotalCall,call_origin,time_billed,time_package,cost_total,cost_extra,calls_notzero,calls_busy,calls_nochannel,calls_error,id_currencies,id_clients,client_type,id_accounts,account,code_name,code_country,id_companies,company_name,id_packages,package_name,disconnect_cause,id_voip_hosts,vh_name,row_date,asr_cur,acd_cur,avg_rate,rate,rate_extra,pdd_avg,scd_total,scd_avg,min_call_date,max_call_date,cc_serial,taxes_costs,Servertype,InvoiceGenerated,StartDatetime,EndDateTime) select GatewayName,RegionCode,ASR,ACD,PDD,SuccessfulCall,FailedCall,TotalMinutes,AmountPay,AmountReceive,Margin,CreatedOn,TotalCall,call_origin,time_billed,time_package,cost_total,cost_extra,calls_notzero,calls_busy,calls_nochannel,calls_error,id_currencies,id_clients,client_type,id_accounts,account,code_name,code_country,id_companies,company_name,id_packages,package_name,disconnect_cause,id_voip_hosts,vh_name,row_date,asr_cur,acd_cur,avg_rate,rate,rate_extra,pdd_avg,scd_total,scd_avg,min_call_date,max_call_date,cc_serial,taxes_costs,Servertype,InvoiceGenerated,StartDatetime,EndDateTime from rms_15mins.cdrdetails; 

INSERT INTO rms.clientsummary (GatewayName,RegionCode,ASR,ACD,PDD,SuccessfulCall,FailedCall,TotalMinutes,AmountPay,AmountReceive,Margin,CreatedOn,TotalCall,call_origin,time_billed,time_package,cost_total,cost_extra,calls_notzero,calls_busy,calls_nochannel,calls_error,id_currencies,id_clients,client_type,id_accounts,account,code_name,code_country,id_companies,company_name,id_packages,package_name,disconnect_cause,id_voip_hosts,vh_name,row_date,asr_cur,acd_cur,avg_rate,rate,rate_extra,pdd_avg,scd_total,scd_avg,min_call_date,max_call_date,cc_serial,taxes_costs,Servertype,InvoiceGenerated,StartDatetime,EndDateTime) select GatewayName,RegionCode,ASR,ACD,PDD,SuccessfulCall,FailedCall,TotalMinutes,AmountPay,AmountReceive,Margin,CreatedOn,TotalCall,call_origin,time_billed,time_package,cost_total,cost_extra,calls_notzero,calls_busy,calls_nochannel,calls_error,id_currencies,id_clients,client_type,id_accounts,account,code_name,code_country,id_companies,company_name,id_packages,package_name,disconnect_cause,id_voip_hosts,vh_name,row_date,asr_cur,acd_cur,avg_rate,rate,rate_extra,pdd_avg,scd_total,scd_avg,min_call_date,max_call_date,cc_serial,taxes_costs,Servertype,InvoiceGenerated,StartDatetime,EndDateTime FROM rms_15mins.clientsummary;

in master
----------
mysql>  select count(*),max(startdatetime),max(enddatetime) from realcdrdetails;
mysql> show master status\G
mysql> explain partitions select * from realcdrdetails;
in slave
--------
mysql> select count(*),max(startdatetime),max(enddatetime) from realcdrdetails;
mysql> show slave status\G
mysql> explain partitions select * from realcdrdetails\G
-------------------------------------
UPDATE `mysql`.`proc` p SET definer = 'root@localhost' WHERE db='rms_stg_live';

GRANT EXECUTE ON PROCEDURE rms_stg_live.`check_regionCode` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`check_regionCodeUpdateNew` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`CreateRateRegionCodeFile` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`DynamicTableCreationForCDR_Details` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`DynamicTableCreationForClientSummary` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`DynamicTableCreationForTempGenband` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`DynamicTableCreationForTempRatedGenband` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`get_cdrDetailForLCR` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`Get_CompanyClient_Vendor` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`Get_Compny_Details` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`GetAccountsById` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`GetRegionCodeByRegionCodeGroups` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`GetRegionCodesByPartitionId` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`GetRegionCodesBySearch` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`GetRegioncodesBysearchdescription` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`GetTotalmin_cdrdetails` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`GetTotalmin_clientsummary` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`GetVendorsByRegionCode` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`InserResellerIdInReseller` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`Insert_compName` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`insertClientMap` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`InsertInToDailyLCRTable` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`insertRate` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`insertsRateNew_new` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`insertRegionCode` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`InsertResellerIdInNgtCom` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`insertsRateNew` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`LCRTemp` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`LCRTempTableGenerator` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`LCRView_SaveData` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`Ngt_Login_User` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`SalesExecutiveAccountMapping` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`SP_DailyClientSummary` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`SP_MonthlyClientSummary` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`spGetRegionCodesBySearch` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`StatsStoredProcedure` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`TestNewLastFinal` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`update_user_map` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`UpdateCollectionNumber` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`updatesRateNew` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`updatesRateNew_new` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`Validate_Company` TO `rmsstaging`@`185.122.206.151`;
GRANT EXECUTE ON PROCEDURE rms_stg_live.`ViewCollectionSheetbyTag` TO `rmsstaging`@`185.122.206.151`;

flush privileges;
------------
#!/bin/bash
database="script_purpose"
bkppath="/home/sreenivas"
read -p "Enter Backup Date(yyyy-mm-dd hh:mm:ss): " bkp_date
echo $bkp_date > $bkppath/message.txt
serverids="1 3 5 10 11 14 16 17 19 26 28 29"
echo -e "\nData Backup Initiated at `date` \n" >> $bkppath/message.txt
echo -e "Server ID,Start Time,sum(totalminutes)" >> $bkppath/message.txt
for server_id in `echo $serverids`
do
query_getserverlist="SELECT ServerID, BufferTime FROM $database.server_details where ServerID='$server_id';"
echo "`mysql --defaults-extra-file=$bkppth/my.cnf -N -e \"$query_getserverlist\"`" >> $bkppath/Server_Details.txt
done
while read line
do
from_time=$bkp_date

------------------------------
max-connections= 1000
lower_case_table_names=1
key-buffer-size = 1024M
max-allowed-packet = 300M
sort_buffer_size = 20M
read_buffer_size = 20M
read_rnd_buffer_size = 80M
myisam_sort_buffer_size = 64M
thread_cache_size = 64
query-cache-size = 512M
innodb-buffer-pool-size = 15G
innodb_buffer_pool_size = 5120M
innodb_additional_mem_pool_size = 128M
innodb_lock_wait_timeout = 300
net_write_timeout = 6000
net_read_timeout = 6000
