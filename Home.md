##Configuration Syntax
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
          connectionStringName="String">
    <field name="String" layout="Layout" layoutType="Type" /><!-- repeated, optional -->
  </target>
</targets>
```
##Parameters
Name | Type | Description | Default | Since |
---- | ---- | ----------- | ------- | ----- |
Name | [String](String) | Name of the target | ElasticSearch | |
Uri  | [String](String) | Uri of a Elasticsearch node. Multiple can be passed comma separated. |  http://localhost:9200 | |
index | [Layout](Layout) | Index to write to, if it doesn't exist it will be created. | logstash-${date:format=yyyy.MM.dd} | |
documentType | [Layout](Layout) | Type of document. | lodgement | |
| includeAllProperties | [Boolean](Boolean) | Optionally include all properties from the log event | False | |
| excludedProperties | [String](String) | Works with _includeAllProperties_ to exclude specific properties. |  | | 
| connectionStringName | [String](String) | Optionally retrieve the Uri from a connection string. | | 1.0.0 |
| throwExceptions | [Boolean](Boolean) | Allows target to rethrow exception when writing to elasticsearch. May be usefull when ElasticSearch target is used within [FallbackGroup](https://github.com/NLog/NLog/wiki/FallbackGroup-target) target. |  false | 1.0.19 |

* _fields_ - A collection of fields. Each field contains a mapping between a NLog layout and a named field.
    * _name_ - Name of the field. [String](String)  
    * _layout_ - Layout that should be used to calculate the value for the field. [Layout](Layout)
    * _layoutType_ - .Net type to convert the field into. [Type](Type) Default: System.String