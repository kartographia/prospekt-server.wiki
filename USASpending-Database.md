## Create Tablespace

```shell
sudo mkdir -p /mnt/raid6/postgresql/usaspending
sudo chown postgres.postgres /mnt/raid6/postgresql/usaspending
sudo -i -u postgres psql -c "CREATE TABLESPACE usaspending LOCATION '/mnt/raid6/postgresql/usaspending';"
```

## Create Roles

```shell
sudo -i -u postgres psql -c "CREATE ROLE api_user WITH CREATEDB CREATEROLE;"
sudo -i -u postgres psql -c "CREATE ROLE root WITH CREATEDB CREATEROLE;"
sudo -i -u postgres psql -c "CREATE ROLE etl_user WITH CREATEDB CREATEROLE;"
```


## Download USA Spending Data
```shell
sudo mkdir -p /mnt/raid0/alexandria/data/spending
cd /mnt/raid0/alexandria/data/spending
sudo mkdir 2024-02-08
cd 2024-02-08
sudo wget https://files.usaspending.gov/database_download/usaspending-db_20240208.zip
sudo unzip usaspending-db_20240208.zip
```


## Load USA Spending Data
```shell

pg_restore --list 2024-02-08
pg_restore --list 2024-02-08 | sed '/MATERIALIZED VIEW DATA/d'


sudo touch restore_2024-02-08.list
sudo chmod 777 restore_2024-02-08.list
pg_restore --list 2024-02-08 | sed '/MATERIALIZED VIEW DATA/d' > restore_2024-02-08.list


sudo -i -u postgres psql -c "create database usaspending_20240208 tablespace usaspending;"

sudo -i -u postgres pg_restore \
--jobs 16 \
--dbname postgresql://localhost:5432/usaspending_20240208 \
--verbose \
--exit-on-error \
--use-list /mnt/raid0/alexandria/data/spending/restore_2024-02-08.list \
/mnt/raid0/alexandria/data/spending/2024-02-08

```

## Create Distinct Tables
The following commands will create lookup tables with distinct values.
```sql
create table distinct_uei as select distinct(awardee_or_recipient_uei) as uei from raw.source_procurement_transaction;
create table distinct_customers as select distinct(funding_agency_name) as customer from raw.source_procurement_transaction;
```
These SQL statements can take some time to execute. You can wrap them as a standalone process like this:
```shell
sudo -i -u postgres nohup psql usaspending_20240208 -c "create table distinct_uei as select distinct(awardee_or_recipient_uei) as uei from raw.source_procurement_transaction;" &
sudo -i -u postgres nohup psql usaspending_20240208 -c "create table distinct_customers as select distinct(funding_agency_name) as customer from raw.source_procurement_transaction;" &
```

## Create Indexes

```sql
SELECT * FROM pg_indexes WHERE schemaname = 'rpt' and tablename='award_search' ORDER BY indexname;

--CREATE INDEX idx_award_search_recipient_uei ON rpt.award_search(recipient_uei);
--CREATE INDEX idx_award_search_naics_code ON rpt.award_search(naics_code);



SELECT * FROM pg_indexes WHERE schemaname='raw' and tablename='source_procurement_transaction' ORDER BY indexname;
CREATE INDEX idx_procurement_transaction_recipient_uei ON raw.source_procurement_transaction(awardee_or_recipient_uei);
```