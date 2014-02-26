Assembly content:

* `IMailSender` interface and `MailSender` class for simple e-mail sending.

### General usage
`MailSender.Default` ambient context provides default `IMailSender` mail sender, can be overwritten.

Default initialization from `App.config` or `Web.config` file:

```xml
<?xml version="1.0"?>

<configuration>
	<configSections>
		<section name="MailSenderSettings" type="System.Configuration.NameValueSectionHandler, System, Version=1.0.5000.0,Culture=neutral, PublicKeyToken=b77a5c561934e089" />
	</configSections>

	<MailSenderSettings>
		<add key="SmtpServerAddress" value="server name or ip address"/>
		<add key="SmtpUserName" value="user name"/>
		<add key="SmtpUserPassword" value="user password"/>
	</MailSenderSettings>
</configuration>

```

### Custom usage
Creates the mail sender with settings from MyMailSenderSettingssection in config file:
```csharp
var mailSender = new MailSender("MyMailSenderSettings");
```
