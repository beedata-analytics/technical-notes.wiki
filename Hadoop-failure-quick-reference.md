This is a quick-reference guide on howto fix issued with hadoop.

1. Check all systems are up like described in the screenshots below. If something different try to restart the service or each individual server if status is different per each server
2. Check there's free space in disks (>80%). If there's not space clean /tmp and /var/log
3. Check there's free space in hdfs (>75%)

## Ambari error-free status. Servers

### beedata-vpn
![beedata-vpn-server-status](https://user-images.githubusercontent.com/7881377/187195970-508ed523-de3a-4b2e-8de1-2778fc03b7b5.png)


### bee1-vpn
![bee1-vpn-server-status](https://user-images.githubusercontent.com/7881377/187195979-3fd9f9a8-fbab-4019-8d19-333927e0a0ad.png)

### bee2-vpn
![bee2-vpn-server-status](https://user-images.githubusercontent.com/7881377/187195994-a8ef818c-40d5-4e18-b263-f05953530e62.png)

### bee3-vpn
![bee3-vpn-server-status](https://user-images.githubusercontent.com/7881377/187196007-d008222e-6699-4e8a-851b-527e3c44ba11.png)

## Ambari error-free status. Service

### General
![ambari-status](https://user-images.githubusercontent.com/7881377/187195440-e4bbd3b9-07b8-45e9-be0e-b1d41b8ad2ce.png)

### HDFS
![hdfs-status](https://user-images.githubusercontent.com/7881377/187195483-b1761c99-3ddc-4522-bcd0-5e6989bacb57.png)
![hdfs-datanode-status](https://user-images.githubusercontent.com/7881377/187195492-25e57a17-e74c-483f-ad15-22c76fd62e35.png)

### MapReduce
![mapreduce2-status](https://user-images.githubusercontent.com/7881377/187195547-412e74d3-508f-4338-a877-e6e284ad20f0.png)

### Hive
![hive-status](https://user-images.githubusercontent.com/7881377/187195593-4bec4b20-af18-40c6-92f2-3eaa07879542.png)

### HBase
![hbase-status](https://user-images.githubusercontent.com/7881377/187195626-739e979f-7653-4573-9998-0b0c2d96c88e.png)
![hbase-regionserver-status](https://user-images.githubusercontent.com/7881377/187195636-7bd7aa72-1768-408b-a5b3-c86b68ce0a91.png)

### Yarn
![yarn-status](https://user-images.githubusercontent.com/7881377/187195794-ccb71547-0a9c-45a9-87d2-04a00b5b86a7.png)
![nodemanager-status](https://user-images.githubusercontent.com/7881377/187195821-e78df226-a41b-48cc-b486-cf0ab1ef8c6b.png)

## Typical issues

### Hbase region servers down

Region servers are down and make hive queries fail, mainy in hbase related resources. See typical error message below

```
[2022-08-29, 07:39:36 UTC] {subprocess.py:89} INFO - ERROR:module:HIVE query execution raised an error: 
"Error while processing statement: FAILED: Execution Error, return code 2 from org.apache.hadoop.hive.ql.exec.tez.TezTask. 
Vertex failed, vertexName=Map 1, vertexId=vertex_1632082885367_32671_1_00, diagnostics=[Vertex vertex_1632082885367_32671_1_00
 [Map 1] killed/failed due to:ROOT_INPUT_INIT_FAILURE, Vertex Input: c initializer failed, 
vertex=vertex_1632082885367_32671_1_00 [Map 1], org.apache.hadoop.hbase.client.RetriesExhaustedException: 
Failed after attempts=36,
```