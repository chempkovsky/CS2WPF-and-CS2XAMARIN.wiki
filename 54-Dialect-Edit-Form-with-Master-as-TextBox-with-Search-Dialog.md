- To modify Edit-form for Dialect View
    - Run Visual Studio and Open “WpfDemo” solution
    - Right Click
        - Literature/LitDialect of "ModelServicesPrismModule"-project
    - And select “Wpf Forms Wizard” menu item to open the Wizard dialog

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki054s01.png)

- Note:
    - On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be saved.

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/img1004.png)

    - Click “Next”-button

- On the second page of the dialog the developer should select existing DbContext file. Select:
    - Dm02Context (project)
    - LitDbContext (context)

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/img1005.png)

    - Click “Next”-button
- On the second page of the dialog the developer should select existing DbContext file. Select:
    - Dm02Context (project)
    - LitDbContext (context)

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/img1005.png)

    - Click “Next”-button

- On the third page of the dialog the developer should select the View. Select:
    - “LitDialectView“. 
    - Set “InputType” as it is shown on the slide. 

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki054s02.png)

- On the fourth page click  “batch processing”-button. “Batch actions” dialog will be shown.
    - Select “01500-EForm.json”
    - Click “Start”-button

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki054s03.png)

- rebuild 
  - ModelInterfacesClassLibrary
  - ModelServicesPrismModule
  - PrismDemoApp
- run Dm04WebApp
- run PrismDemoApp
  - Navigate to Dialect(lform)
  - Open "Modify Item"-dialog

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki054s04.png)

- Click "Search"-button for Language or Country

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki054s05.png)

