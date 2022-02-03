### Prerequisites

`sudo yum install java-<version_number>-openjdk-headless.x86_64`

**If you want to use pwgen later on you need to Setup EPEL on your system with sudo yum install epel-release and install the package with sudo yum install pwgen.**

***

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

***

### Start Service

```
sudo systemctl daemon-reload
sudo systemctl enable mongod.service
sudo systemctl start mongod.service
```

***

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

***

### Configure Elasticsearch

Modify the Elasticsearch configuration file `(/etc/elasticsearch/elasticsearch.yml)` and set the cluster name to `graylog` and uncomment `action.auto_create_index: false` to enable the action:

**This might not be there so add it**

```
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch.service
sudo systemctl restart elasticsearch.service
```

***

## Graylog

`sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm`
`sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins`

## Graylog Configuration **SUPER IMPORTANT**

Read the instructions within the configurations file and edit as needed, located at /etc/graylog/server/server.conf. Additionally add password_secret and root_password_sha2 as *these are mandatory and Graylog will not start without them.*

**MAKE SURE THE ABOVE PASSWORDS ARE SET**

***

### Set Graylog ip

To be able to connect to Graylog you should set http_bind_address to the public host name or a public IP address of the machine you can connect to.

```
sudo systemctl daemon-reload
sudo systemctl enable graylog-server.service
sudo systemctl start graylog-server.service
```

***

# Configuring Agents to send logs to Graylog

<img width="731" alt="newconf" src="https://user-images.githubusercontent.com/36571775/152285417-a1380033-eeaf-400f-9c1f-e4562ee25dd3.PNG">

add ports

***

## Viewing logs in Graylog

[reference](https://www.graylog.org/post/how-to-use-graylog-as-a-syslog-server)

1. Go to System -> Inputs
2. Create new input
3. Specify SyslogUDP
4. Specify new port (514 old) new 1514. This is because anything lower that 1024 needs sudo

***

## Reflections

In this lab there were a lot of difficulties. The biggest included Graylog not starting and logs not showing up. The first problem was due to instructional oversight when setting the config. It is mandatory to set a password and sha password for graylog to start. I also installed the wrong version of java. The other issue, logs not showing, ended up being a typo. Other than that, everything else went smoothly. Going slow, following instructions, and giving myself enough time to do the lab most time prevents these errors.

***

### Resources

https://docs.graylog.org/docs/centos

https://snapcraft.io/install/pwgen-tyhicks/centos


