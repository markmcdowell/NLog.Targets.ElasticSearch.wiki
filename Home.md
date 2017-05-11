## Configuration Syntax
```xml
<targets>
  <target xsi:type="ElasticSearch" 
          name="String"
          uri="String"
          index="Layout"
          documentType="Layout"
          throwExceptions="Boolean"
          includeAllProperties="Boolean"
          excludedProperties="String"
          connectionStringName="String"
          disableAutomaticProxyDetection="Boolean"
          pipeline="String">
    <field name="String" layout="Layout" layoutType="Type" /><!-- repeated, optional -->
  </target>
</targets>
```
## Parameters
* _name_ - Name of the target. [String](String) 
* _uri_ - Uri of a Elasticsearch node. Multiple can be passed comma seperated. [String](String) Default: http://localhost:9200  
* _index_ - Index to write to, if it doesn't exist it will be created. [Layout](Layout) Default: logstash-${date:format=yyyy.MM.dd}  
* _documentType_ - Type of document. [Layout](Layout) Default: logevent  
* _fields_ - A collection of fields. Each field contains a mapping between a NLog layout and a named field.
    * _name_ - Name of the field. [String](String)  
    * _layout_ - Layout that should be used to calculate the value for the field. [Layout](Layout)
    * _layoutType_ - .Net type to convert the field into. [Type](Type) Default: System.String
* _includeAllProperties_ - Optionally include all properties from the log event. [Boolean](Boolean) Default: False
* _excludedProperties_ - Works with _includeAllProperties_ to exclude specific properties. [String](String)
* _connectionStringName_ - Optionally retrieve the Uri from a connection string. [String](String)
* _throwExceptions_ (since version 1.0.19) - Allows target to rethrow exception when writing to elasticsearch. May be usefull when ElasticSearch target is used within [FallbackGroup](https://github.com/NLog/NLog/wiki/FallbackGroup-target) target. [Boolean](Boolean) Default: false
* _disableAutomaticProxyDetection_ (since version 2.0.5) - Optionally disable automatic proxy detection. [Boolean](Boolean)
* _pipeline_ - Name of the [pipeline](https://www.elastic.co/guide/en/elasticsearch/reference/master/ingest.html) defined on ingestion node. [String](String) 