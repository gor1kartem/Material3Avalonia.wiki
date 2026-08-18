**Navigation & AppBar Architecture**

In standard theme implementations (such as standard FluentTheme), the main navigation bar is located at the container level within `NavigationPage`. However, page transition animations occur specifically between `ContentPage` instances. Because of this PageTransitions do not apply for navigation bar, Header changes without animation and back button appears instantly.

https://github.com/user-attachments/assets/2c6afb9d-b29f-4611-94dd-9118d8d7eb13

To achieve better animations, the `NavigationPage` top bar height is set to `0` by default (`BarHeight="0"`) (It becomes invisible). Instead, a dedicated `AppBar` control is embedded inside the template of `ContentPage`. As a result, the header and action buttons animate alongside the rest of the page during slide and fade transitions.

https://github.com/user-attachments/assets/6e3ab488-5e4d-48b0-920f-749ebd512fa1


> ⚠️ **`NavigationPage.TopCommandBar` is Hidden by Default**
> Because the `NavigationPage` top bar is hidden by default (`BarHeight="0"`), the attached property **`NavigationPage.TopCommandBar` will not be visible on screen**. Any controls or action buttons assigned to this property remain inside the collapsed container bar. You should use **`ContentPage.TopCommandBar`** instead. 

```xml
<!-- ❌ The "Save" button will NOT be displayed -->
<ContentPage xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             Header="Edit Profile">

    <NavigationPage.TopCommandBar>
        <!-- This button will NOT appear on screen! -->
        <Button Content="Save" Command="{Binding SaveCommand}" />
    </NavigationPage.TopCommandBar>

    <StackPanel Padding="16">
        <TextBox Watermark="Enter name..." />
    </StackPanel>
</ContentPage>

```

---

**Restoring Classic Navigation Bar Behavior**

If your layout requires the traditional top bar behavior—where a single static `NavigationPage` header remains fixed at the top while content slides beneath it—you can override the default styles using custom classes.

Apply styles `NavigationPage.ShowAppBar` to restore the container-level bar, and `ContentPage.HideAppBar` to collapse the page-level `AppBar`.

**XAML Configuration**

```xml
<Window ...>
    <NavigationPage Classes="ShowAppBar"></NavigationPage>
</Window>
```
```xml
<ContentPage Classes="HideAppBar>
   ...
</ContentPage>

```
This allows you to use both `NavigationPage.TopCommandBar` and `ContentPage.TopCommandBar`

***

You can apply these styles for the whole app in `app.axaml`
```xml
<Application xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             x:Class="SampleApp.App"
             RequestedThemeVariant="Default"
             xmlns:material="clr-namespace:MaterialTheme;assembly=MaterialTheme">
             <!-- "Default" ThemeVariant follows system theme variant. "Dark" or "Light" are other available options. -->

    <Application.Styles>
        <FluentTheme />
        <material:MaterialTheme></material:MaterialTheme>
        <Style Selector="ContentPage">
            <Setter Property="Classes.HideAppBar" Value="True"></Setter>
        </Style>
        <Style Selector="NavigationPage">
            <Setter Property="Classes.ShowAppBar" Value="True"></Setter>
        </Style>
    </Application.Styles>
</Application>  
```
**Usage Example**

```xml
<!-- Container with visible top navigation bar -->
<NavigationPage Classes="ShowAppBar">
    
    <!-- Child page with local AppBar hidden -->
    <ContentPage Classes="HideAppBar" Header="Home">
        <!-- Page content goes here -->
    </ContentPage>
    
</NavigationPage>

```