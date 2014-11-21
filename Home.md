##Configuration Syntax
```xml
<targets>
  <target xsi:type="ElasticSearch" 
          name="String"
          host="String"
          port="Integer"
          index="Layout"
          documentType="Layout">
    <field name="String" layout="Layout" /><!-- repeated, optional -->
  </target>
</targets>
```
##Parameters
###General Options
* _name_ - Name of the target. [String](String) 
 
###Connection Options
* _host_ - Host the Elasticsearch node is running on. [String](String) Default: localhost  
* _port_ - Port the Elasticsearch node is running on. [Integer](Integer) Default: 9200  

###Data Options
* _index_ - Index to write to, if it doesn't exist it will be created. [Layout](Layout) Default: logstash-${shortdate}  
* _documentType_ - Type of document. [Layout](Layout) Default: logevent  
* _fields_ - A collection of fields. Each field contains a mapping between a NLog layout and a named field.
    * _name_ - Name of the field. [String](String)  
    * _layout_ - Layout that should be used to calculate the value for the field. [Layout](Layout)