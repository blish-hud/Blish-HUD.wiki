There are two versions of the Blish HUD application. There is a standard release and a "Sentry" release. The Sentry release includes a special tool that automatically submits errors and crashes to me so that I can review them.

If you would prefer Blish HUD not auto submit any kind of error messages, the standard release of the application does not include any of this functionality. I appreciate anyone who is willing to utilize the Sentry version as it will help me take care of any bugs much easier now and in the future. The "Sentry" functionality will always be optional and there will always be two versions of the application to reflect this.

**What information does Sentry send?**

| Item | Why | Some Details |
| --- | --- | --- |
| The error message | So we know what went wrong. | Example: "NanoXml.NanoXmlParsingException Start/end tag name mismatch: overlaydata and markercategory" |
| The Blish HUD version and build number | So we know which build's source to review. | Example: "0.4.2-dev+188" |
| Your locale | So we can take into account issues that may be specific to your region. | Example: "English (United States)" This is important for bugs related to reading numbers that use , vs. a . for the decimal place |
| The version of Windows you are running | So we can know if it's a bug unique to that version of Windows. | Example: "Windows 10.0.18362" |
| A snapshot of your Blish HUD log file at the time of the error or crash | To get additional context about what may have happened. | |
| The version of Guild Wars 2 | To identify if the issue is related to the Guild Wars 2 version | Example: "98656" |
| What modules you have installed, the version they are, and if they are enabled | So we can determine if the error is due to an outdated module or combination of modules. | { Enabled: False, Name: Compass, Namespace: bh.general.compass, Version: 1.1.0 } |