Instead of adding all security components into Navbar we define a pair of Features with security components as a child.

### AdminUsers Feature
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
