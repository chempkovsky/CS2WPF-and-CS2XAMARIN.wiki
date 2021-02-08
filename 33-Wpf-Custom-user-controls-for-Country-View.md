- Preparation steps to first run Dm04WebApp
    - Set up default constructor of LitDbContext

```java
        public LitDbContext() : base("name=LitConnection") { }
```
    - Set up connection strings in the Web.config
```xml
    <add name="DefaultConnection"
    connectionString="Data Source=SVR2016SQL2017;Initial Catalog=AspNetDm04WebAppSecurity;Persist Security Info=True;User ID=sa;Password=YOUR_PASSWORD"
    providerName="System.Data.SqlClient" />
    <add name="LitConnection"
    connectionString="Data Source=SVR2016SQL2017;Initial Catalog=LitStorageDm04WebApp;Persist Security Info=True;User ID=sa;Password=YOUR_PASSWORD"
    providerName="System.Data.SqlClient" />
```
    - Db Migration is not used for this demo app. Instead the following code have been executed in the small console app to create  Data Base on the SQL server

```java
        Database.SetInitializer(new DropCreateDatabaseAlways<LitDbContext>());
        LitDbContext db = new LitDbContext();
        db.LitCountryDbSet.FirstOrDefault();
        MessageBox.Show("The database was successfully created.", "Done", 
            MessageBoxButton.OK, MessageBoxImage.Information);
        Database.SetInitializer(new CreateDatabaseIfNotExists<LitDbContext>());
```
- To Generate C# classes for the Country View
    - Run Visual Studio and Open “WpfDemo” solution
    - Under ModelInterfacesClassLibrary-project create folder 
        - Literature/LitCountry
    - Right Click the folder
        - Literature/LitCountry
    - And select “Wpf Forms Wizard” menu item to open the Wizard dialog

- Note:
    - On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be saved.

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki033s01.png)

    - Click “Next”-button
- On the second page of the dialog the developer should select existing DbContext file. Select:
    - Dm02Context (project)
    - LitDbContext (context)

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/img1005.png)

    - Click “Next”-button
- On the third page of the dialog the developer should select the View. Select:
    - “LitCountryView“. 
- In the left panel select “UI List Properties” node and check "Shown" for all:
    - Iso3
    - Iso2
    - CountryName

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki033s02.png)

- In the left panel of the same page of the dialog select “UI Form Properties” node and check Shown for both properties. Set “InputType” as it is shown on the slide. 

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki033s03.png)

    - Click “Next”-button

- On the fourth page click  “batch processing”-button. “Batch actions” dialog will be shown.
    - Select “01100-Intefaces.json”
    - Click “Start”-button

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/img1008.png)

    - Close both dialogs

- Under ModelServicesPrismModule-project create folder 
    - Literature/LitCountry
    - Right Click the folder
        - Literature/LitCountry
    - And select “Wpf Forms Wizard” menu item to open the Wizard dialog
    - Repeat all the steps until the “Batch Actions” dialog box appears.
    - Note:
        - The developer should not define again
            - “UI List Properties”
            - “UI Form Properties”
        - All settings were saved during the first batch.
- In “Batch actions” dialog
    - Select **“01400-ApiService.json”**
      - Click “Start”-button
    - Select **“01420-SForm.json”**
      - Click “Start”-button
    - Select **“01500-Eform.json”**
      - Click “Start”-button
    - Select **“01600-Lform.json”**
      - Click “Start”-button
    - Close both dialogs
- Note #1:
    - Sform is a search form for the given View
    - Eform is an Edit form for the given View
    - Lform is a wrapper for the two forms above.
- Note #2:
    - Sform and Eform are the basic forms with all the user interface logic for the given View.
    - Other forms are wrappers for these two.
- Under ModelServicesPrismModule-project
  - open the file "Literature/LitCountry/LitCountryViewService.cs" and follow the instruction at the beginning of the file:
```java
/*
    In the file of IModule-class of the project for the current service the following lines of code must be inserted:

        public void RegisterTypes(IContainerRegistry containerRegistry)
        {
            ...
            containerRegistry.Register<ILitCountryViewService, LitCountryViewService>();
            ...
        }
*/
```
- Under ModelServicesPrismModule-project
  - open the file "Literature/LitCountry/ViewModels/LitCountryViewSformViewModel.cs" and follow the instruction at the beginning of the file
  - open the file "Literature/LitCountry/ViewModels/LitCountryViewSdlgViewModel.cs" and follow the instruction at the beginning of the file
  - open the file "Literature/LitCountry/ViewModels/LitCountryViewEformViewModel.cs" and follow the instruction at the beginning of the file
  - open the file "Literature/LitCountry/ViewModels/LitCountryViewEformViewModel.cs" and follow the instruction at the beginning of the file
  - open the file "Literature/LitCountry/ViewModels/LitCountryViewLformViewModel.cs" and follow the instruction at the beginning of the file
  - open the file "Literature/LitCountry/ViewModels/LitCountryViewLformViewModel.cs" and follow the instruction at the beginning of the file
- Under ModelServicesPrismModule-project add the following lines of code into RegisterTypes()-method of the ModelServicesPrismModuleModule.cs
```java
            // temporaty declaration for test only
            containerRegistry.RegisterForNavigation<LitCountryViewLformUserControl, LitCountryViewLformViewModel>("LitCountryViewLformUserControl");
```
- Under ModelServicesPrismModule-project the RegisterTypes()-method of the ModelServicesPrismModuleModule.cs becomes as follows
```java
        public void RegisterTypes(IContainerRegistry containerRegistry)
        {
            ...
            containerRegistry.Register<ILitCountryViewService, LitCountryViewService>();
            // According to requirements of the "LitCountryViewSformViewModel.cs"-file of "ModelServicesPrismModule"-project. 
            ViewModelLocationProvider.Register<LitCountryViewSformUserControl, LitCountryViewSformViewModel>();
            // According to requirements of the "LitCountryViewSformViewModel.cs"-file of "ModelServicesPrismModule"-project. 
            containerRegistry.Register<UserControl, LitCountryViewSformUserControl>("LitCountryViewSformUserControl");
            // According to requirements of the "LitCountryViewSdlgViewModel.cs"-file of "ModelServicesPrismModule"-project. 
            containerRegistry.RegisterDialog<LitCountryViewSdlgUserControl, LitCountryViewSdlgViewModel>("LitCountryViewSdlgViewModel");
            // According to requirements of the "LitCountryViewEformViewModel.cs"-file of "ModelServicesPrismModule"-project. 
            ViewModelLocationProvider.Register<LitCountryViewEformUserControl, LitCountryViewEformViewModel>();
            // According to requirements of the "LitCountryViewEformViewModel.cs"-file of "ModelServicesPrismModule"-project. 
            containerRegistry.Register<UserControl, LitCountryViewEformUserControl>("LitCountryViewEformUserControl");
            // According to requirements of the "LitCountryViewEdlgViewModel.cs"-file of "ModelServicesPrismModule"-project. 
            containerRegistry.RegisterDialog<LitCountryViewEdlgUserControl, LitCountryViewEdlgViewModel>("LitCountryViewEdlgViewModel");
            // According to requirements of the "LitCountryViewLformViewModel.cs"-file of "ModelServicesPrismModule"-project. 
            ViewModelLocationProvider.Register<LitCountryViewLformUserControl, LitCountryViewLformViewModel>();
            // According to requirements of the "LitCountryViewLformViewModel.cs"-file of "ModelServicesPrismModule"-project. 
            containerRegistry.Register<UserControl, LitCountryViewLformUserControl>("LitCountryViewLformUserControl");
            // According to requirements of the "LitCountryViewLdlgViewModel.cs"-file of "ModelServicesPrismModule"-project. 
            containerRegistry.RegisterDialog<LitCountryViewLdlgUserControl, LitCountryViewLdlgViewModel>("LitCountryViewLdlgViewModel");


            // temporaty declaration for test only
            containerRegistry.RegisterForNavigation<LitGenreViewLformUserControl, LitGenreViewLformViewModel>("LitGenreViewLformUserControl");
            containerRegistry.RegisterForNavigation<LitEditionViewLformUserControl, LitEditionViewLformViewModel>("LitEditionViewLformUserControl");
            containerRegistry.RegisterForNavigation<LitCountryViewLformUserControl, LitCountryViewLformViewModel>("LitCountryViewLformUserControl");
        }
```
- Open "ViewModels\MainWindowViewModel.cs"-file of the PrismDemoApp-project
- Modify _MainMenu variable as shown
```java
IEnumerable<IWebServiceFilterMenuInterface> _MainMenu = new ObservableCollection<IWebServiceFilterMenuInterface>()
{
  new WebServiceFilterMenuViewModel() { Id = "000", Caption="Home", IconName="Home",  IconColor="Primary", Data="HomeUserControl", Command=RoutedCommandExt.MainMenuCommand},
  new WebServiceFilterMenuViewModel() { Id = "001", Caption="LitGenre Lform", IconName="TableRefresh",  IconColor="Primary", Data="LitGenreViewLformUserControl", Command=RoutedCommandExt.MainMenuCommand},
  new WebServiceFilterMenuViewModel() { Id = "001", Caption="LitEdition Lform", IconName="TableRefresh",  IconColor="Primary", Data="LitEditionViewLformUserControl", Command=RoutedCommandExt.MainMenuCommand},
  new WebServiceFilterMenuViewModel() { Id = "001", Caption="Country Lform", IconName="TableRefresh",  IconColor="Primary", Data="LitCountryViewLformUserControl", Command=RoutedCommandExt.MainMenuCommand},

};
```
- rebuild 
  - ModelInterfacesClassLibrary
  - ModelServicesPrismModule
  - PrismDemoApp
- run Dm04WebApp
- run PrismDemoApp
- In the app click "LitEdition Lform"-menu item and add a pair of records

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki033s04.png)

