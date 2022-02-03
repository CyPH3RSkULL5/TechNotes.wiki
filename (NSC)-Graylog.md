### Prerequisites

`sudo yum install java-<version_number>-openjdk-headless.x86_64`

**If you want to use pwgen later on you need to Setup EPEL on your system with sudo yum install epel-release and install the package with sudo yum install pwgen.**

## Mongo DB

add this repo `/etc/yum.repos.d/mongodb-org.repo`

```
[mongodb-org-4.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
```

After that, install the latest release of MongoDB with sudo yum install mongodb-org.

### Start Service

```
sudo systemctl daemon-reload
sudo systemctl enable mongod.service
sudo systemctl start mongod.service
```

## Elasticsearch

First install the Elastic GPG key with `rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch` then add the repository file `/etc/yum.repos.d/elasticsearch.repo` with the following contents:

```
[elasticsearch-7.x]
name=Elasticsearch repository for 7.x packages
baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
```

`sudo yum install elasticsearch-oss.`

### Configure Elasticsearch

Modify the Elasticsearch configuration file `(/etc/elasticsearch/elasticsearch.yml)` and set the cluster name to `graylog` and uncomment `action.auto_create_index: false` to enable the action:

**This might not be there so add it**

```
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch.service
sudo systemctl restart elasticsearch.service
```

## Graylog

`sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm`
`sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins`

### Resources

https://docs.graylog.org/docs/centos


