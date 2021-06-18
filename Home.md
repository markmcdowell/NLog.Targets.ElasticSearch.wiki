## Configuration Syntax
```xml
<targets>
  <target xsi:type="ElasticSearch" 
          name="String"
          uri="Layout"
          cloudId="Layout"
          apiKeyId="String"
          apiKey="String"
          index="Layout"
          documentType="Layout"
          includeAllProperties="Boolean"
          includeDefaultFields="Boolean"
          excludedProperties="String"
          disableAutomaticProxyDetection="Boolean"
          requireAuth="Boolean"
          username="Layout"
          password="Layout">
    <field name="String" layout="Layout" layoutType="Type" /><!-- repeated, optional, if includeDefaultFields=true, you need to explicitly specify fields, otherwise, will use the properties found in the exception object  -->
  </target>
</targets>
```
## Parameters
* _name_ - Name of the target. [String](String) 
* _uri_ - Uri of a Elasticsearch node. Multiple can be passed comma separated. Ignored if cloud id is provided. [Layout](Layout) Default: http://localhost:9200  
* _index_ - Index to write to, if it doesn't exist it will be created. [Layout](Layout) Default: logstash-${date:format=yyyy.MM.dd}  
* _documentType_ - Type of document. [Layout](Layout) Default: _doc
  > Version 7.2 (and older) used the default `logevent` but it has now been [deprecated](https://www.elastic.co/guide/en/elasticsearch/reference/current/removal-of-types.html).

  > When connecting to Elastic-Server 8.0 make sure to use `documentType=""` to avoid unknown parameter error.
* _opCodeCreate_ (since version 7.5.0) - Change OpCode from the default `index` to `create` for support of data-streams in Elastic 7.9 [Boolean](Boolean). Default: False
* _fields_ - A collection of fields. Each field contains a mapping between a NLog layout and a named field.
    * _name_ - Name of the field. [String](String)  
    * _layout_ - Layout that should be used to calculate the value for the field. [Layout](Layout)
    * _layoutType_ - .Net type to convert the field into. [Type](Type) Default: System.String
* _includeDefaultFields_ (since version 7.6.0) - Always include the `<field>` for `@timestamp`, `level`, `message` and `exception`.  [Boolean](Boolean) Default: True
* _includeAllProperties_ - Include LogEvent Properties captured from structured logging. [Boolean](Boolean) Default: False
   <!-- optional, if cloudId, apiKey and apiKeyId is provided, ApiKeyAuthenticationCredentials will be used, otherwise, BasicAuthenticationCredentials is used -->
* _excludedProperties_ - Works with _includeAllProperties_ to exclude specific properties. [String](String)
* _maxRecursionLimit_ (since version 7.2.0) - Limits how far the reflection will go down the object graph. Default: -1
    * -1 = No limits without reference loop checking (Default - Can give stackoverflow/deadlock for complex objects)
    * 0 = No reflection only perform object ToString
    * 1 = Simple reflection where only direct properties are included.
    * 2 = Full reflection but with checking of reference loops
* _enableJsonLayout_ (since version 7.3.0) - Provided own [JsonLayout](https://github.com/NLog/NLog/wiki/JsonLayout) (Ex. [EcsLayout](https://www.nuget.org/packages/Elastic.CommonSchema.NLog/)), instead of relying on ElasticSearch.Net JsonSerialization. [Boolean](Boolean). Default: False
* _disableAutomaticProxyDetection_ (since version 2.0.5) - Optionally disable automatic proxy detection. [Boolean](Boolean)
* _disablePing_ (since version 5.1.0) - Set it to true to disable use of ping to checking if node is alive. [Boolean](Boolean)
* _enableHttpCompression_ (since version 5.1.0) - Set it to true to enable HttpCompression (Must be enabled on server). [Boolean](Boolean)
* _disableCertificateValidation_ (since version 7.2.0) - Set it to true to disable SSL certificate validation. [Boolean](Boolean)
* _pipeline_ (since version 5.1.0) -Optionally configure pipeline. [Layout](Layout)
* _proxyAddress_ (since version 7.2.0) - Optionally configure proxy address. [Layout](Layout)
* _proxyUserName_ (since version 7.2.0) - Optionally configure proxy login username. [Layout](Layout)
* _proxyPassword_ (since version 7.2.0) - Optionally configure proxy login password. [Layout](Layout)
* _requireAuth_ - Optionally enable basic authentication. [Boolean](Boolean) Default: False
* _cloudId_ - Id for Elastic Cloud hosted deployment. [Layout](Layout) Default: `empty` 
* _username_ - Username for basic authentication for Elastic Cloud using `BasicAuthenticationCredentials`. [Layout](Layout)
* _password_ - Password for basic authentication for Elastic Cloud using `BasicAuthenticationCredentials`. [Layout](Layout)
* _apiKeyId_ - (since version 7.6.) - API key authentication for Elastic Cloud using `ApiKeyAuthenticationCredentials`. [Layout](Layout)
* _apiKey_ - (since version 7.6.) - API key authentication for Elastic Cloud using `ApiKeyAuthenticationCredentials`. [Layout](Layout)

###  Including MDLC as Field (NET Core - BeginScope)

```xml
<target xsi:type="ElasticSearch">
    <field name="mdlc" layoutType="System.Object">
        <layout xsi:type="JsonLayout" includeMdlc="true" />
    </field>
</target>
```

### Using ConnectionString for ElasticSearch Uri

#### Example of appsettings.json
```json
{
  "ConnectionStrings": {
    "ElasticUrl": "http://localhost:9200"
  }
}
```
Can be extracted using [${configsetting}](https://github.com/NLog/NLog/wiki/ConfigSetting-Layout-Renderer) from [NLog.Extensions.Logging](https://www.nuget.org/packages/NLog.Extensions.Logging) nuget package:

* `${configsetting:item=ConnectionStrings.ElasticUrl}`

#### Example of app.config:
```xml
<configuration>
  <connectionStrings>
    <add name="ElasticUrl" connectionString="http://localhost:9200"/>
  </connectionStrings>
</configuration>
```
Can be extracted using [${appsetting}](https://github.com/NLog/NLog/wiki/AppSetting-Layout-Renderer) from when using NLog 4.6.5:

* `${appsetting:item=ConnectionStrings.ElasticUrl}`

### Disable reflection of certain object types:

Skips reflecttion for System.Uri-types and instead just do object.ToString():
```xml
<target xsi:type="ElasticSearch">
   <typeconverter objecttype="System.Uri, System.Private.Uri" />
</target>
```