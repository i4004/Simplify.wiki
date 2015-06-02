Provides `IMailSender` interface and `MailSender` class for simple e-mail sending.

With mail sender your can easily send mail messages.

Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.Mail/)

### General usage
`MailSender.Default` ambient context provides default mail sender.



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

Mail sending example:

```csharp
MailSender.Default.Send("mymail@somedomain.com", "mailrecepient@somedomain.com", "Mail subject!", "Mail message, can be full HTML page");
```

Mail sender includes anti-spam message pool, which is ON by default and default pool message life time is 120 min.
Whenever message is sending via `MailSender`, it's body will be added to anti-spam pool. At the next time, when another message with the same body is sent in next 120 minutes after first message is sent then the message will not be sent. It is useful, for example, if you have some windows service, which is doing some processing every minute and so on, and it is started to throwing same exceptions every minute, then the `MailSender` will prevent it from spamming.
Anti-spam pool can be turned off via configuration.

You can specify body for anti-spam pool checking separately from mail message body. For example, if you have some "current time" information in your body, which will be changing every time message sends, and anyway your want to use anti-spam pool, then you can provide that message body without time information as separated parameter, for example:

```csharp
var message = "Some problem was happened at: ";
MailSender.Default.Send("mymail@somedomain.com", "mailrecepient@somedomain.com", "Some problem was happened at: ", message + DateTime.Now, message);
```

Also, you can specify multiple recepients, carbon copy recipients and attachements:

```csharp
MailSender.Default.Send("mymail@somedomain.com", new List<string> { "address1@somedomain.com", "address2@somedomain.com" }, new List<string> { "address3@somedomain.com", "address4@somedomain.com" },
				"Mail subject!", "Mail message, can be full HTML page", null,
				new Attachment(ms, "Attachement title.xls", "application/vnd.ms-excel"));
```

Or send message separately to recipients:

```csharp
MailSender.Default.SendSeparately("mymail@somedomain.com", new List<string> { "address1@somedomain.com", "address2@somedomain.com" }, "Mail subject!", "Mail message, can be full HTML page");
```

### Custom usage
`MailSender` can be instantiated with specified settings section in config file:

```csharp
MailSender(string configurationSectionName = "MailSenderSettings")
```

Can be instantiated with custom parameters:

```csharp
MailSender(string smtpServerAddress, int smtpServerPortNumber, string smtpUserName, string smtpUserPassword,
	bool enableSsl = false, bool antiSpamMessagesPoolOn = true, int antiSpamPoolMessageLifeTime = 125)
```

Can be instantiated with custom settings implementation:
```csharp
MailSender(IMailSenderSettings mailSenderSettings)
```

#### Custom configuration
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

		<!-- Setting SMTP server port address, default value is 25 -->
		<add key="SmtpServerPortNumber" value="25"/>

		<!-- Turn on and off anti-spam message pool, by default pool is on -->
		<add key="AntiSpamMessagesPoolOn" value="true"/>

		<!-- Setting anti-spam pool message life time (min), default value is 120 -->
		<add key="AntiSpamPoolMessageLifeTime" value="120"/>

		<!-- Enables SSL for connection (default value is: false) -->
		<add key="EnableSsl" value="true"/>
	</MailSenderSettings>
</configuration>
```
