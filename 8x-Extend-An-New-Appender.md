## 扩展配置文件格式和扩展插件的配置驱动

nxlog4go在go lang环境下还希望达到扩展性目标。例如：

* 程序员可根据喜好和系统一致性要求，使用其它配置文件类型。例如：

  + json

  + windows ini
  
  + key-value NOSQL
  
  + SQL with json encoding recoder

  + ...

* 程序员可根据自己的扩展新的Appender。例如：

  + syslog
  
  + windows system event
  
  + protobuf encoder

  + ...

* 用新的配置文件格式驱动新的Appender