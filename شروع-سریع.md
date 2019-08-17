<div dir="RTL">
برای استفاده از هَندی‌کنترل در برنامه‌ی خودتان، گام‌های زیر را دنبال کنید:

## راه ساده
تنها کافیست قالب‌ هَندی‌کنترل را از فروشگاه دانلود و نصب نمایید.

در این روش، شما نیازی به اضافه کردن چیزهای دیگر پس از نصب هَندی‌کنترل ندارید. پروژه‌ی جدیدی با استفاده از قالب هَندی‌کنترل ایجاد نمایید.

![HandyControl-VSIX](https://github.com/ghost1372/HandyControls/blob/develop/Resources/vsixTemplate.png)

| [هَندی‌کنترل](https://marketplace.visualstudio.com/items?itemName=HandyOrg.handycontrolforvs2019) | [ هَندی‌کنترل (نسخه‌ی سفارشی)](https://marketplace.visualstudio.com/items?itemName=MahdiHosseini.HandyControls) |
| ------------- | --------- |



## نصب هَندی‌کنترل با استفاده از ناگِت
[نسخه‌ی عادی در ناگِت](https://www.nuget.org/packages/HandyControl)

کامَند زیر را در Package Manager وارد کنید.
```
Install-Package HandyControl
```
یا می‌توانید از نسخه‌ی سفارشی شده هَندی‌کنترل استفاده کنید
(نسخه‌ی سفارشی شده حاوی تقویم شمسی و کلاس های هلپر می باشد)

لیست کامل کنترل های موجود در نسخه سفارشی از [اینجا ](https://github.com/ghost1372/HandyControls/wiki/Documentation#features-included-in-handycontrols-this-is-a-custom-version-based-on-original-handycontrol) قابل مشاهده است

[نسخه‌ی سفارشی‌شده در ناگِت](https://www.nuget.org/packages/HandyControls)
```
Install-Package HandyControls
```
</div>

<div dir="RTL">

### این تکه کد را به صورت زیر در App.xaml وارد کنید:

</div>

```XML
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="pack://application:,,,/HandyControl;component/Themes/SkinDefault.xaml"/>
            <ResourceDictionary Source="pack://application:,,,/HandyControl;component/Themes/Theme.xaml"/>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

<div dir="RTL">

### تکه کد زیر، سبک پنجره‌ی اصلی برنامه‌ی شما را به حالت محو شده تغییر می‌دهد:

</div>

```XML
<hc:BlurWindow x:Class="WpfApplication.MainWindow"
                      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                      xmlns:hc="https://handyorg.github.io/handycontrol"
                      Title="MainWindow"
                      Style="{StaticResource WindowBlur}"
                      Height="600"
                      Width="800">
  <Grid>

    <!-- your content -->

  </Grid>
</hc:BlurWindow>
```

```csharp
namespace WpfApplication
{
  public partial class MainWindow
  {
    public MainWindow()
    {
      InitializeComponent();
    }
  }
}
```