### Note 1:
In "A7 Security: Authorization (ViewModels)"-article It was described of how to import ViewModel definition. Not only the ViewModels definitions were imported, but also the Web Api service definitions, UI List Properties and UI Form Properties. Thus, there is no need to make any customizations before generating the code. The only thing to do is make sure that there were no errors during the import operation.

### Instructions:
- Run Viisual Studion 2019
- Open the “WpfDemo” solution, which is located in the folder:
  - C:\Development\WpfDemo

### Step #1 Interfaces:
- Right click `root`-node of ModelInterfacesClassLibrary-project 
  - Open Wpf Forms Wizard

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s001.png)

  - click next button on the first page

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s002.png)

- On the second page 
  - select aspnetchckdbcontext - DBcontext
  - click Next-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s01.png)

- On the third page 
  - select any item except `==Context==`. For instance, select **aspnetdashboardView**.
  - click Next-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s02.png)

- On the fourth page 
  - click 'Batch processing'-button
  - Batch Actions dialog will shown

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s03.png)

- In 'Batch Actions' dialog
  - select 14210-AspNetAllInterfacesBatch.json
  - click 'Start'-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s04.png)

Close 'Batch Actions' dialog and close Wpf Forms Wizard. Here is a result:

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s05.png)

### Step #2 Classes:
- Right click `root`-node of ModelServicesPrismModule-project 
  - Open Wpf Forms Wizard

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s003.png)
  - click next button on the first page

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s004.png)

- On the second page 
  - select aspnetchckdbcontext - DBcontext
  - click Next-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s01.png)

- On the third page 
  - select any item except `==Context==`. For instance, select **aspnetdashboardView**.
  - click Next-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s02.png)
- On the fourth page 
  - click 'Batch processing'-button
  - Batch Actions dialog will shown

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s03.png)

- In 'Batch Actions' dialog
  - select 14220-AspNetAllModelsBatch.json
  - click 'Start'-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s06.png)

- In 'Batch Actions' dialog
  - select 14230-AspNetAllServicesBatch.json
  - click 'Start'-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s07.png)


- In 'Batch Actions' dialog
  - select 14240-AspNetAllSformsBatch.json
  - click 'Start'-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s08.png)

- In 'Batch Actions' dialog
  - select 14250-AspNetAllEformsBatch.json
  - click 'Start'-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s09.png)

- In 'Batch Actions' dialog
  - select 14260-AspNetAllLformsBatch.json
  - click 'Start'-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s10.png)

- In 'Batch Actions' dialog
  - select 14270-AspNetAllO2mMaskBatch.json
  - click 'Start'-button

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s11.png)

Close 'Batch Actions' dialog and close Wpf Forms Wizard. Here is a result:

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s12.png)

### Step #3 dependency injection:
#### dependency injection of Services:
Open each file for all nested folders under "services/asp"-folder of ModelServicesPrismModule-project and follow the instructions at the beginning of the file:

![DB structure](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki0B1s13.png)

As a result, in the "ModelServicesPrismModuleModule.cs"-file the following lines of code will be added to the body of "RegisterTypes(IContainerRegistry containerRegistry)"-method:

````csharp
        public void RegisterTypes(IContainerRegistry containerRegistry)
        {
            ...
            // asp
            containerRegistry.Register<IAspnetdashboardViewService, AspnetdashboardViewService>();
            containerRegistry.Register<IAspnetdashboardViewServiceCopyPermission, AspnetdashboardViewServiceCopyPermission>();
            containerRegistry.Register<IAspnetmodelViewService, AspnetmodelViewService>();
            containerRegistry.Register<IAspnetmodelViewServiceCopyPermission, AspnetmodelViewServiceCopyPermission>();
            containerRegistry.Register<IAspnetrolemaskViewService, AspnetrolemaskViewService>();
            containerRegistry.Register<IAspnetroleViewService, AspnetroleViewService>();
            containerRegistry.Register<IAspnetusermaskViewService, AspnetusermaskViewService>();
            containerRegistry.Register<IAspnetusermaskViewServicePermission, AspnetusermaskViewServicePermission>();
            containerRegistry.Register<IAspnetuserrolesViewService, AspnetuserrolesViewService>();
            containerRegistry.Register<IAspnetuserViewService, AspnetuserViewService>();

        }
````
#### dependency injection of ViewModels: