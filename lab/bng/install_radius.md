# set ip adddress

cat << EOF | sudo tee /etc/netplan/01_net.yaml
network:
  version: 2
  ethernets:
    eth0:
        addresses: [ 192.168.251.100/24]
        routes:
        - to: 0.0.0.0/0
          via: 192.168.251.254
        nameservers:
          addresses: [ 192.168.1.1 ]
EOF
sudo netplan apply
sudo hostname radius
hostname | sudo tee /etc/hostname


# update system

sudo apt -y update && sudo apt -y upgrade


# install freeradius + postgres


sudo apt install freeradius postgresql freeradius-postgresql

# create admin user for postgres

sudo -s
su - postgres
createuser radius --no-superuser --no-createdb --no-createrole -P
createdb radius --owner=radius
exit


# load freeradius schema into postgres

sudo -s
cd /etc/freeradius/3.0/mods-config/sql/main/postgresql
psql -U radius -h localhost radius < schema.sql
psql -U radius -h localhost  radius < setup.sql

# edit radius configuration 

sudo vi /etc/freeradius/3.0/radiusd.conf

# $INCLUDE clients.conf
$INCLUDE mods-enabled/sql

vi /etc/freeradius/3.0/sites-enabled/default
vi /etc/freeradius/3.0/sites-enabled/inner-tunnel

# files
sql

disable "files"
enable "sql"

sudo ln -s  /etc/freeradius/3.0/mods-available/sql  /etc/freeradius/3.0/mods-enabled/sql

sudo vi  /etc/freeradius/3.0/mods-available/sql
dialect = "postgresql"  
read_clients = yes
# driver = "rlm_sql_null"
driver = "rlm_sql_${dialect}"
# radius_db = "radius"
radius_db = "dbname=radius host=localhost user=radius password=pass01"

# load data into radius database

cat << EOF | tee radius1.sql
insert into nas (nasname,secret,shortname) values ('192.168.251.11','pass01','bng1');
insert into radcheck (username,attribute,value,op) values ('user1','Cleartext-Password','pass01',':=');
insert into radcheck (username,attribute,value,op) values ('user2','Cleartext-Password','pass01',':=');
EOF
psql -U radius -h localhost radius < radius1.sql


cat << EOF | tee bng_lab.sql 
insert into radcheck (username,attribute,value,op) values ('cpe1','Cleartext-Password','pass01',':=');
insert into radcheck (username,attribute,value,op) values ('cpe2','Cleartext-Password','pass01',':=');
insert into radcheck (username,attribute,value,op) values ('cpe3','Cleartext-Password','pass01',':=');
insert into radcheck (username,attribute,value,op) values ('cpe4','Cleartext-Password','pass01',':=');

insert into radcheck (username,attribute,value,op) values ('cpe1','Simultaneous-Use','1',':=');
insert into radcheck (username,attribute,value,op) values ('cpe2','Simultaneous-Use','1',':=');
insert into radcheck (username,attribute,value,op) values ('cpe3','Simultaneous-Use','1',':=');
insert into radcheck (username,attribute,value,op) values ('cpe4','Simultaneous-Use','1',':=');

insert into radreply (username,attribute,value,op) values ('cpe1','ERX-Ingress-Policy-Name','police-5M',':=');
insert into radreply (username,attribute,value,op) values ('cpe1','ERX-Egress-Policy-Name','police-5M',':=');
insert into radreply (username,attribute,value,op) values ('cpe1','ERX-IPv6-Ingress-Policy-Name','police-5Mv6',':=');
insert into radreply (username,attribute,value,op) values ('cpe1','ERX-IPv6-Egress-Policy-Name','police-5Mv6',':=');


insert into radreply (username,attribute,value,op) values ('cpe2','ERX-Ingress-Policy-Name','police-10M',':=');
insert into radreply (username,attribute,value,op) values ('cpe2','ERX-Egress-Policy-Name','police-10M',':=');
insert into radreply (username,attribute,value,op) values ('cpe2','ERX-IPv6-Ingress-Policy-Name','police-10Mv6',':=');
insert into radreply (username,attribute,value,op) values ('cpe2','ERX-IPv6-Egress-Policy-Name','police-10Mv6',':=');


insert into radreply (username,attribute,value,op) values ('cpe3','ERX-Ingress-Policy-Name','police-1M',':=');
insert into radreply (username,attribute,value,op) values ('cpe3','ERX-Egress-Policy-Name','police-1M',':=');
insert into radreply (username,attribute,value,op) values ('cpe3','ERX-IPv6-Ingress-Policy-Name','police-1Mv6',':=');
insert into radreply (username,attribute,value,op) values ('cpe3','ERX-IPv6-Egress-Policy-Name','police-1Mv6',':=');

insert into radreply (username,attribute,value,op) values ('cpe4','ERX-Ingress-Policy-Name','police-5M',':=');
insert into radreply (username,attribute,value,op) values ('cpe4','ERX-Egress-Policy-Name','police-5M',':=');
insert into radreply (username,attribute,value,op) values ('cpe4','ERX-IPv6-Ingress-Policy-Name','police-5Mv6',':=');
insert into radreply (username,attribute,value,op) values ('cpe4','ERX-IPv6-Egress-Policy-Name','police-5Mv6',':=');

insert into radreply (username,attribute,value,op) values ('cpe1','ERX-Virtual-Router-Name','isp1',':=');
insert into radreply (username,attribute,value,op) values ('cpe2','ERX-Virtual-Router-Name','isp2',':=');
insert into radreply (username,attribute,value,op) values ('cpe3','ERX-Virtual-Router-Name','isp3',':=');
insert into radreply (username,attribute,value,op) values ('cpe4','ERX-Virtual-Router-Name','isp2',':=');

insert into radreply (username,attribute,value,op) values ('cpe1','ERX-IPv4-Input-Service-Set','sset1',':=');
insert into radreply (username,attribute,value,op) values ('cpe1','ERX-IPv6-Input-Service-Set','sset1',':=');
insert into radreply (username,attribute,value,op) values ('cpe1','ERX-IPv4-Input-Service-Filter','sf1',':=');
insert into radreply (username,attribute,value,op) values ('cpe1','ERX-IPv6-Input-Service-Filter','sf1v6',':=');

insert into radreply (username,attribute,value,op) values ('cpe2','ERX-IPv4-Input-Service-Set','sset1',':=');
insert into radreply (username,attribute,value,op) values ('cpe2','ERX-IPv6-Input-Service-Set','sset1',':=');
insert into radreply (username,attribute,value,op) values ('cpe2','ERX-IPv4-Input-Service-Filter','allow',':=');
insert into radreply (username,attribute,value,op) values ('cpe2','ERX-IPv6-Input-Service-Filter','allowv6',':=');

insert into radreply (username,attribute,value,op) values ('cpe3','ERX-IPv4-Input-Service-Set','sset1',':=');
insert into radreply (username,attribute,value,op) values ('cpe3','ERX-IPv6-Input-Service-Set','sset1',':=');
insert into radreply (username,attribute,value,op) values ('cpe3','ERX-IPv4-Input-Service-Filter','sf1',':=');
insert into radreply (username,attribute,value,op) values ('cpe3','ERX-IPv6-Input-Service-Filter','sf1v6',':=');

insert into radreply (username,attribute,value,op) values ('cpe4','ERX-IPv4-Input-Service-Set','sset1',':=');
insert into radreply (username,attribute,value,op) values ('cpe4','ERX-IPv6-Input-Service-Set','sset1',':=');
insert into radreply (username,attribute,value,op) values ('cpe4','ERX-IPv4-Input-Service-Filter','allow',':=');
insert into radreply (username,attribute,value,op) values ('cpe4','ERX-IPv6-Input-Service-Filter','allowv6',':=');

EOF

psql -U radius -h localhost radius < bng_lab.sql

## bng configuration

