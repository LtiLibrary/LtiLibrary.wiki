* [You must add a reference to assembly netstandard](#you-must-add-a-reference-to-assembly-netstandard)

## You must add a reference to assembly netstandard

Try adding the following code in web.config
```
<system.web>
  <compilation targetFramework="4.7.2"> 
    <assemblies>
      <add assembly="netstandard, Version=2.0.0.0, Culture=neutral, PublicKeyToken=cc7b13ffcd2ddd51"/>
    </assemblies>
  </compilation> 
  <httpRuntime targetFramework="4.7.1" />
  ...
```
