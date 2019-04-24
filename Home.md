## Configuration Syntax
```xml
<targets>
  <target xsi:type="ElasticSearch" 
          name="String"
          uri="String"
          index="Layout"
          documentType="Layout"
          includeAllProperties="Boolean"
          excludedProperties="String"
          connectionStringName="String"
          disableAutomaticProxyDetection="Boolean"
          requireAuth="Boolean"
          username="String"
          password="String">
    <field name="String" layout="Layout" layoutType="Type" /><!-- repeated, optional -->
  </target>
</targets>
```
## Parameters
* _name_ - Name of the target. [String](String) 
* _uri_ - Uri of a Elasticsearch node. Multiple can be passed comma separated. [String](String) Default: http://localhost:9200  
* _index_ - Index to write to, if it doesn't exist it will be created. [Layout](Layout) Default: logstash-${date:format=yyyy.MM.dd}  
* _documentType_ - Type of document. [Layout](Layout) Default: logevent  
* _fields_ - A collection of fields. Each field contains a mapping between a NLog layout and a named field.
    * _name_ - Name of the field. [String](String)  
    * _layout_ - Layout that should be used to calculate the value for the field. [Layout](Layout)
    * _layoutType_ - .Net type to convert the field into. [Type](Type) Default: System.String
* _includeAllProperties_ - Optionally include all properties from the log event. [Boolean](Boolean) Default: False
* _excludedProperties_ - Works with _includeAllProperties_ to exclude specific properties. [String](String)
* _connectionStringName_ - Optionally retrieve the Uri from a connection string. [String](String)
* _disableAutomaticProxyDetection_ (since version 2.0.5) - Optionally disable automatic proxy detection. [Boolean](Boolean)
* _requireAuth_ - Optionally enable basic authentication. [Boolean](Boolean) Default: False
* _username_ - Username for basic authentication. [String](String)
* _password_ - Password for basic authentication. [String](String)
* _DisablePing_ - Set it to true to disable use of ping to checking if node is alive.  [Boolean]

###  Including MDLC as Field (NET Core - BeginScope)

```xml
<target xsi:type="ElasticSearch">
    <field name="mdlc" layoutType="System.Object">
        <layout xsi:type="JsonLayout" includeMdlc="true" />
    </field>
</target>
```