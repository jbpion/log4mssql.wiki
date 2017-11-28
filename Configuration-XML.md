The configuration XML loosely follows the log4net XML.

The XML definition must be within "log4mssql" tags. You then create an appender element, indicate its layout, and then define the root logger. The log4mssql framework does not support logger inheritance.

The type is always either a function or stored procedure. It will always be in the "LoggerBase" schema. "Appenders" are named "LoggerBase.Appender_". Different appenders support different "layouts" which is turn support different message patterns.

Here is an example:
```
<log4mssql>
  <appender name="Example-Console-Logger" type="LoggerBase.Appender_ConsoleAppender">
    <layout type="LoggerBase.Layout_PatternLayout">
      <conversionPattern value="%timestamp %level %logger-%message" />
    </layout>
  </appender>
  <root>
    <level value="DEBUG" />
    <appender-ref ref="Example-Console-Logger" />
  </root>
</log4mssql>
```