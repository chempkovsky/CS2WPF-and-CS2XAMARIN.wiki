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
    - Db Migration is not used for this demo app. Instead the following code have been executed in the small console app to create  Data Base on the SQL server. At the moment, tables of countries, languages and dialects must be populated with data. Please add a static class to the console app:
```java
    public static class DbHelpers
    {
        public static void PopulateCounties(this LitDbContext db)
        {
            CultureInfo[] cultureInfos = CultureInfo.GetCultures(CultureTypes.AllCultures & CultureTypes.SpecificCultures);
            foreach (CultureInfo cultureInfo in cultureInfos)
            {
                if (string.IsNullOrEmpty(cultureInfo.Name)) continue;
                RegionInfo regionInfo = new RegionInfo(cultureInfo.Name);
                if (!db.LitCountryDbSet.Any(c => (c.Iso3 == regionInfo.ThreeLetterISORegionName) && (c.Iso2 == regionInfo.TwoLetterISORegionName)))
                {
                    LitCountry сountry = new LitCountry()
                    {
                        Iso3 = regionInfo.ThreeLetterISORegionName,
                        Iso2 = regionInfo.TwoLetterISORegionName,
                        CountryName = regionInfo.EnglishName
                    };
                    db.LitCountryDbSet.Add(сountry);
                    db.SaveChanges();
                    db.Entry(сountry).State = System.Data.Entity.EntityState.Detached;
                }
            }
        }
        public static void PopulateLanguages(this LitDbContext db)
        {
            CultureInfo[] cultureInfos = CultureInfo.GetCultures(CultureTypes.NeutralCultures);
            foreach (CultureInfo cultureInfo in cultureInfos)
            {
                if (string.IsNullOrEmpty(cultureInfo.Name)) continue;
                if (!db.LitLanguageDbSet.Any(l => (l.Iso3 == cultureInfo.ThreeLetterISOLanguageName) && (l.Iso2 == cultureInfo.TwoLetterISOLanguageName)))
                {
                    LitLanguage lang = new LitLanguage()
                    {
                        Iso3 = cultureInfo.ThreeLetterISOLanguageName,
                        Iso2 = cultureInfo.TwoLetterISOLanguageName,
                        LanguageName = cultureInfo.EnglishName
                    };
                    db.LitLanguageDbSet.Add(lang);

                    db.SaveChanges();
                    db.Entry(lang).State = System.Data.Entity.EntityState.Detached;
                }
            }
        }
        public static void PopulateDialects(this LitDbContext db)
        {
            CultureInfo[] cultureInfos = CultureInfo.GetCultures(CultureTypes.AllCultures & CultureTypes.SpecificCultures);
            foreach (CultureInfo cultureInfo in cultureInfos)
            {
                if (string.IsNullOrEmpty(cultureInfo.Name)) continue;
                RegionInfo regionInfo = new RegionInfo(cultureInfo.Name);

                if (!db.LitLanguageDbSet.Any(l => (l.Iso3 == cultureInfo.ThreeLetterISOLanguageName) && (l.Iso2 == cultureInfo.TwoLetterISOLanguageName)))
                {
                    continue;
                }
                if (!db.LitCountryDbSet.Any(c => (c.Iso3 == regionInfo.ThreeLetterISORegionName) && (c.Iso2 == regionInfo.TwoLetterISORegionName)))
                {
                    continue;
                }
                if (db.LitDialectDbSet.Any(d => d.DialectId == cultureInfo.Name))
                {
                    continue;
                }
                if (!db.LitDialectDbSet.Any(d =>
                    (d.Iso3CntrRef == regionInfo.ThreeLetterISORegionName) && (d.Iso2CntrRef == regionInfo.TwoLetterISORegionName) &&
                    (d.Iso3LngRef == cultureInfo.ThreeLetterISOLanguageName) && (d.Iso2LngRef == cultureInfo.TwoLetterISOLanguageName)))
                {
                    LitDialect dialect = new LitDialect()
                    {
                        DialectId = cultureInfo.Name,

                        Iso3CntrRef = regionInfo.ThreeLetterISORegionName,
                        Iso2CntrRef = regionInfo.TwoLetterISORegionName,

                        Iso3LngRef = cultureInfo.ThreeLetterISOLanguageName,
                        Iso2LngRef = cultureInfo.TwoLetterISOLanguageName,

                        DialectName = cultureInfo.EnglishName
                    };
                    db.LitDialectDbSet.Add(dialect);
                    db.SaveChanges();
                    db.Entry(dialect).State = System.Data.Entity.EntityState.Detached;
                }
            }
        }
        public static void InsertGenger(this LitDbContext db, int GenreId, string GenreName)
        {
            if (!db.LitGenreDbSet.Any(l => (l.GenreName == GenreName)))
            {
                LitGenre genre = new LitGenre()
                {
                    GenreId = GenreId,
                    GenreName = GenreName
                };
                db.LitGenreDbSet.Add(genre);
                db.SaveChanges();
                db.Entry(genre).State = System.Data.Entity.EntityState.Detached;
            }
        }
        public static void PopulateGengers(this LitDbContext db)
        {
            db.InsertGenger(1, "Literary novel");
            db.InsertGenger(2, "Literary story");
            db.InsertGenger(3, "Literary essay");
            db.InsertGenger(4, "Literary poem");
            db.InsertGenger(5, "Literary short story");
            db.InsertGenger(6, "Literary play");

        }
        public static void InsertEdition(this LitDbContext db, int EditionId, string EditionName)
        {
            if (!db.LitEditionDbSet.Any(l => (l.EditionName == EditionName)))
            {
                LitEdition edition = new LitEdition()
                {
                    EditionId = EditionId,
                    EditionName = EditionName
                };
                db.LitEditionDbSet.Add(edition);
                db.SaveChanges();
                db.Entry(edition).State = System.Data.Entity.EntityState.Detached;
            }
        }
        public static void PopulateEditions(this LitDbContext db)
        {
            InsertEdition(db, 1, "First Edition");
            InsertEdition(db, 2, "Second Edition");
            InsertEdition(db, 3, "Third Edition");
            InsertEdition(db, 4, "Fourth Edition");
        }
    }
``` 
Having "DbHelpers"-class we add six additional lines of code

```java
        Database.SetInitializer(new DropCreateDatabaseAlways<LitDbContext>());
        LitDbContext db = new LitDbContext();
        db.LitDialectDbSet.FirstOrDefault();
        MessageBox.Show("The database was successfully created.", "Done", 
            MessageBoxButton.OK, MessageBoxImage.Information);
        Database.SetInitializer(new CreateDatabaseIfNotExists<LitDbContext>());
// six lines have been added to the code
        db.PopulateCounties();
        db.PopulateLanguages();
        db.PopulateDialects();
        db.PopulateGengers();
        db.PopulateEditions();
        MessageBox.Show("The data was inserted.", "Done", MessageBoxButton.OK, MessageBoxImage.Information);

```
***Console application execution throws the following exception:***
```http
System.Data.SqlClient.SqlException
  HResult=0x80131904
Message = Inserting the FOREIGN KEY constraint "FK_dbo.LitPublishers_dbo.LitCountries_Iso3CntrRef_Iso2CntrRef" on the "LitPublishers" table may result in loops or multiple cascading paths. Specify ON DELETE NO ACTION or ON UPDATE NO ACTION, or change other FOREIGN KEY constraints.
Failed to create constraint or index.
```
***To fix the issue:***
- open LitDbContext.cs-file of Dm02Context-project
- goto "OnModelCreating(DbModelBuilder modelBuilder)"-method
- modify "LitPublisher-to-Country" ForeigKey definition as follows:
```java
            modelBuilder.Entity<LitPublisher>().HasRequired(d => d.Country)
                .WithMany(m => m.Publishers)
                .HasForeignKey(d => new { d.Iso3CntrRef, d.Iso2CntrRef })
                .WillCascadeOnDelete(false); 
```
     ".WillCascadeOnDelete(false)" added to the definition 
- To Generate C# classes for the Manuscript View
    - Run Visual Studio and Open “WpfDemo” solution
    - Under ModelInterfacesClassLibrary-project create folder 
        - Literature/LitBook
    - Right Click the folder
        - Literature/LitBook
    - And select “Wpf Forms Wizard” menu item to open the Wizard dialog
