Это дополнение-провайдер добавляет в TbSync возможность синхронизации протоколом  CalDAV & CardDAV.

![](https://raw.githubusercontent.com/jobisoft/DAV-4-TbSync/master/screenshots/AddAccount.png)

Most CalDAV & CardDAV servers provide a discovery service, which allows to use just the plain server name (FQDN) like "cloud.server.com" as server URL. TbSync will find all available calendars and address books and there is no need to know any specific URLs for individual address books or calendars. If this does not work because your server does not provide the discovery service, you have to enter the full path to the dav server itself, like "cloud.server.com/SOGo/dav".

Этот провайдер также включает в себя некоторые предварительно определенные профили настройки для простой настройки аккаунтов iCloud, Yahoo!, Fruux и других:

![](https://raw.githubusercontent.com/jobisoft/DAV-4-TbSync/master/screenshots/sercviceselection.png)

Этот провайдер на самом деле не реализует протокол CalDAV, но добавит найденные календари к Lightning и позволит Lightning управлять синхронизацией.