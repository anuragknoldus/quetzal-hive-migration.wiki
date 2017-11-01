### Steps to Install HIVE
* Download and Rename Hadoop using the following command:-
> wget http://redrockdigimark.com/apachemirror/hadoop/common/hadoop-2.8.2/hadoop-2.8.2.tar.gz -O hadoop.tar.gz
* Download and Rename Hive from using the following command :- 
> wget http://redrockdigimark.com/apachemirror/hive/hive-2.3.0/apache-hive-2.3.0-bin.tar.gz -O hive.tar.gz
* To extract the tar file for Hadoop and Hive use the command below -
> tar -xzvf hadoop.tar.gz
> tar -xzvf hive.tar.gz
* Edit the ".bashrc" file to add path as HADOOP_HOME and HIVE_HOME.
> gedit .bashrc
* Run below command to make the changes work in same terminal.
> source .bashrc
* Navigate to hive/conf and create hive-site.xml file

`<configuration>
<property>
<name>hive.metastore.schema.verification</name>
<value>false</value>
</property>
<property>
<name>hive.metastore.warehouse.dir</name>
<value>file:///tmp</value>
<description></description>
</property>
<property>
<name>fs.default.name</name>
<value>file:///tmp</value>
</property>
</configuration>`

* Create a copy for **hive-env.sh.template** as **hive-env.sh** and update the path for Hadoop in _HADOOP_HOME_ and _HIVE_CONF_DIR_.
* By default, Hive uses Derby database. Initialize Derby database.
> bin/schematool -initSchema -dbType derby
* Launch Hive.
> hive
