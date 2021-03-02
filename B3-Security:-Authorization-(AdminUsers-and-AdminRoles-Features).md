Instead of adding all security components into Navbar we define a pair of Features with security components as a child.

## AdminRoles Feature
- Create `asp\AdminRoles\UserControls`-subfolder under `FeatureServicesPrismModule`-project
- Create `asp\AdminRoles\ViewModels`-subfolder under `FeatureServicesPrismModule`-project
- Right click `asp\AdminRoles\UserControls`-folder
- Open FeatureScripts Wizard

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s001.png)

- On the first page click "Next"-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s002.png)

- On the second page
  - select aspnetchckdbcontext-DBcontext
  - click Next-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s01.png)

- On the third page
  - click Add-button
  - Feature-dialog will be shown

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s02.png)

- In Feature-dialog
  - Type AdminUsers
  - check
    - aspnetdashboardView (01598-LformUserControl.xaml)
    - aspnetmodelView (01598-LformUserControl.xaml)
    - aspnetroleView (01598-LformUserControl.xaml)
    - aspnetroleView (02122-O2mMaskUserControl.xaml)
    - aspnetrolemaskView (01598-LformUserControl.xaml)
  - click Save button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s03.png)

- You are On the third page again
  - click Next-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s04.png)

- On the fourth page 
  - Select "30100-FtrUserControl.xaml.cs" 
  - Click Next-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s05.png)

- On the fifth page 
  - Select "FtrUserControl.xaml.cs.t4" 
  - Click "Next"-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s06.png)

- On the sixth page 
  - Click "Save"-button
  - Click "Next"-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s07.png)

- You are On the third page again
  - click Next-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s04.png)

- On the fourth page 
  - Select "30102-FtrUserControl.xaml" 
  - Click Next-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s08.png)

- On the fifth page 
  - Select "FtrUserControl.xaml.t4" 
  - Click "Next"-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s09.png)

- On the sixth page 
  - Click "Save"-button
  - close the dialog

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s10.png)

- Right click `asp\AdminRoles\ViewModels`-folder
- Open FeatureScripts Wizard

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s003.png)

- On the first page click "Next"-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s004.png)

- On the third page
  - select "AdminRoles"
  - click Next-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s11.png)

- On the fourth page 
  - Select "30104-FtrViewModel.cs" 
  - Click Next-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s12.png)

- On the fifth page 
  - Select "FtrViewModel.cs.t4" 
  - Click "Next"-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s13.png)

- On the sixth page 
  - Click "Save"-button
  - Close the dialog

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s14.png)

open "AdminRolesFtrViewModel.cs"-file and follow the instructions

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s15.png)

As a result, the following lines of code will be added to the body of "RegisterTypes"-method of "FeatureServicesPrismModuleModule.cs"-file
````csharp
        public void RegisterTypes(IContainerRegistry containerRegistry)
        {
            ... 
            // According to requirements of the "AdminRolesFtrViewModel.cs"-file of "FeatureServicesPrismModule"-project. 
            containerRegistry.RegisterForNavigation<AdminRolesFtrUserControl, AdminRolesFtrViewModel>("AdminRolesFtrUserControl");
         }
````

- Open "MainWindowViewModel.cs"-file and add one line to the definition of "_MainMenu"-var
````csharp
        IEnumerable<IWebServiceFilterMenuInterface> _MainMenu = new ObservableCollection<IWebServiceFilterMenuInterface>()
        {
          ...
          new WebServiceFilterMenuViewModel() { Id = "001", Caption = "AdminRoles Feature", IconName = "TableRefresh",  IconColor = "Primary", Data = "AdminRolesFtrUserControl", Command = RoutedCommandExt.MainMenuCommand},
        }
````
- run Dm04WebApp-app
- run PrismDemoApp-app
- click "AdminRoles Feature"-navigation menu
- here is a result
 
## AdminUsers Feature

## AdminUsers Feature
- Create `asp\AdminUsers\UserControls`-subfolder under `FeatureServicesPrismModule`-project
- Create `asp\AdminUsers\ViewModels`-subfolder under `FeatureServicesPrismModule`-project
- Repeat the steps described above to create AdminUsers Feature
- Include in the list of the AdminUsers Feature:
  - aspnetroleView  (01598-LformUserControl.xaml)
  - aspnetuserView  (01598-LformUserControl.xaml)
  - aspnetuserView  (02122-O2mMaskUserControl.xaml)
  - aspnetuserView  (01698-O2mUserControl.xaml)
  - aspnetuserrolesView  (01598-LformUserControl.xaml)

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s17.png)

open "AdminUsersFtrViewModel.cs"-file and follow the instructions

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s18.png)

As a result, the following lines of code will be added to the body of "RegisterTypes"-method of "FeatureServicesPrismModuleModule.cs"-file
````csharp
        public void RegisterTypes(IContainerRegistry containerRegistry)
        {
            ... 
            // According to requirements of the "AdminUsersFtrViewModel.cs"-file of "FeatureServicesPrismModule"-project. 
            containerRegistry.RegisterForNavigation<AdminUsersFtrUserControl, AdminUsersFtrViewModel>("AdminUsersFtrUserControl");
         }
````
- Open "MainWindowViewModel.cs"-file and add one line to the definition of "_MainMenu"-var
````csharp
        IEnumerable<IWebServiceFilterMenuInterface> _MainMenu = new ObservableCollection<IWebServiceFilterMenuInterface>()
        {
          ...
          new WebServiceFilterMenuViewModel() { Id = "001", Caption = "AdminUsers Feature", IconName = "TableRefresh",  IconColor = "Primary", Data = "AdminUsersFtrUserControl", Command = RoutedCommandExt.MainMenuCommand},

        }
````
- run Dm04WebApp-app
- run PrismDemoApp-app
- click "AdminUsers Feature"-navigation menu
- here is a result

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B3s19.png)
