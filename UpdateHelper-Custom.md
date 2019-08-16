you can use UpdateHelper for checking application updates

first you must create xml file like this:
```
<?xml version="1.0" encoding="utf-8"?>
  <AppVersion>
    <version>2.5.100.0</version>
    <url>https://github.com/ghost1372/HandyControls/releases</url>
    <changelog>
    Added UpdateHelper
    </changelog>
  </AppVersion>
```
then you must upload this file to github or any host that support raw view. example for [github](https://raw.githubusercontent.com/ghost1372/HandyControls/develop/Updater.xml)

Whenever your program is updated, just modify this file

now we can check for update
```
var isExist = UpdateHelper.IsNewVersionExist("https://raw.githubusercontent.com/ghost1372/HandyControls/develop/Updater.xml");
            if(isExist)
            {
                Growl.InfoGlobal("New Version Found!");
                lblUrl.Content = UpdateHelper.URL;
                txtChangelog.Text = UpdateHelper.ChangeLog;
            }
            else
            {
                Growl.ErrorGlobal("you are using latest version");
                lblUrl.Content = string.Empty;
                txtChangelog.Text = string.Empty;
            }
```
If the update is available, the download link and its description are available as follows
```
txtUrl.Text = UpdateHelper.URL;
txtChangelog.Text = UpdateHelper.ChangeLog;
```