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

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/img1004.png)

    - Click “Next”-button

- On the second page of the dialog the developer should select existing DbContext file. Select:
    - Dm02Context (project)
    - LitDbContext (context)

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki033s01.png)

    - Click “Next”-button

- On the third page of the dialog the developer should select the View. Select:
    - “LitLanguageView“. 
- In the left panel select “UI List Properties” node and check "Shown" for all:
    - Iso3
    - Iso2
    - LanguageName

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki041s01.png)

- In the left panel of the same page of the dialog select “UI Form Properties” node and check Shown for both properties. Set “InputType” as it is shown on the slide. 

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki041s02.png)

    - Click “Next”-button

- On the fourth page click  “batch processing”-button. “Batch actions” dialog will be shown.
    - Select “01100-Intefaces.json”
    - Click “Start”-button

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/img1008.png)

    - Close both dialogs

- Right Click
    - src/services/lit-language-view
    - And select “Add/JavaScript Wizard” menu item to open the Wizard dialog.
    - Repeat all the steps until the “Batch Actions” dialog box appears.
    - Note:
        - The developer should not define again
            - “UI List Properties”
            - “UI Form Properties”
        - All settings were saved during the first batch
    - In “Batch actions” dialog
        - Select “01400-WebApiService.json”
        - Click “Start”-button
        - Close both dialogs
- Right Click
    - src/components/lit-language-view
    - And select “Add/JavaScript Wizard” menu item to open the Wizard dialog.
    - Repeat all the steps until the “Batch Actions” dialog box appears.
    - Note:
        - The developer should not define again
            - “UI List Properties”
            - “UI Form Properties”
        - All settings were saved during the first batch.

- In “Batch actions” dialog
    - Select **“01420-SForm.json”**
      - Click “Start”-button
    - Select **“01500-EForm.json”**
      - Click “Start”-button
    - Select **“01600-LForm.json”**
      - Click “Start”-button
    - Close both dialogs
```html
    <LitLanguageViewLformComponent/>
```
- In ”app-glbl-settings.service.tsx” set the correct URL of getWebApiPrefix method
- With the VS 2019 run WebApi app (that is a server side) and with VS Code run LipApp (that is client side)

- Note #1:
    - Sform is a search form for the given View
    - Eform is an Edit form for the given View
    - Lform is a wrapper for the two forms above.
- Note #2:
    - Sform and Eform are the basic forms with all the user interface logic for the given View.
    - Other forms are wrappers for these two.
