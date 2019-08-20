

| Available Themes        |                             |
| ----------------------- | --------------------------- |
| WindowBlur     | WindowWin10        |

To use the WindowBlur theme, you need to change Window to **BlurWindow** and set Style to **WindowBlur** in your main window
```
<hc:BlurWindow 
  Style={StaticResources WindowBlur}
...
```
Create a function in your App.cs file like this:
```
using HandyControl.Data;
public static SystemVersionInfo GetSystemVersionInfo()
        {
            var managementClass = new ManagementClass("Win32_OperatingSystem");
            var instances = managementClass.GetInstances();
            foreach (var instance in instances)
            {
                if (instance["Version"] is string version)
                {
                    var nums = version.Split('.').Select(int.Parse).ToList();
                    var info = new SystemVersionInfo(nums[0], nums[1], nums[2]);
                    return info;
                }
            }
            return default(SystemVersionInfo);
        }
```
now in your app.cs file and OnStartup func add this line:
```
ConfigHelper.Instance.SetSystemVersionInfo(GetSystemVersionInfo());
```
then in your window make sure your Controls background is **Transparent**

```Background="Transparent"```

***

![](https://github.com/HandyOrg/HandyOrgResource/blob/master/HandyControl/Resources/BlurWindow.png)

***

# Dark & Light & Violet Mode
there is 3 accent color that you can use in your application. for start you must create a function in your app.cs

```
internal void UpdateSkin(SkinType skin)
        {
             ResourceDictionary skins0 = Resources.MergedDictionaries[0];
            skins0.MergedDictionaries.Clear();
            skins0.MergedDictionaries.Add(ResourceHelper.GetSkin(skin));

            ResourceDictionary skins1 = Resources.MergedDictionaries[1];
            skins1.MergedDictionaries.Clear();
            skins1.MergedDictionaries.Add(new ResourceDictionary
            {
                Source = new Uri("pack://application:,,,/HandyControl;component/Themes/Theme.xaml")
            });
            
            Current.MainWindow?.OnApplyTemplate();
        }
```

now you can change your accent color from every where Do that in this way:

### Light Mode
```((App)Application.Current).UpdateSkin(SkinType.Default);```

### Dark Mode
```((App)Application.Current).UpdateSkin(SkinType.Dark);```

### Violet Mode
```((App)Application.Current).UpdateSkin(SkinType.Violet);```

***

![](https://github.com/HandyOrg/HandyOrgResource/blob/master/HandyControl/Resources/DarkTheme.png)