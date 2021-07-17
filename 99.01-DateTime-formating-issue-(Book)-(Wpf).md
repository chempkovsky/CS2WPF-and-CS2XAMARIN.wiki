- Please take a close look at two slides below
  - Book Lform 
  - "Publication date"-column has a time suffix="12:00:00AM"

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki099s01.png)

  - Manuscript Lform 
  - "Completion date"-column is shown without time suffix.

![picture](https://github.com/chempkovsky/CS2WPF/blob/master/img/imgwiki099s02.png)


Let's look at the CompletionDate-field of LitManuscript-entity
````csharp
 [Display(Description = "Date Of Manuscript Completion (not Required)", Name = "Completion Date", Prompt = "Enter Completion Date", ShortName = "Completion Date")]
 [DataType(DataType.Date)]
 [Required]
 public DateTime CompletionDate { get; set; }
````
And let's look at the PublicationDate-field of LitBook-entity
````csharp
 [Display(Description = "Publication Date", Name = "Publication Date", Prompt = "Enter Publication Date", ShortName = "Publication Date")]
 public DateTime PublicationDate { get; set; }
````
CompletionDate-field of LitManuscript-entity has additional attribure
````csharp
 [DataType(DataType.Date)]
````
**It affects formatting!!!!!**