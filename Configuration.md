**Layout**

Layout is a configuration file which is used to identify the file and its properties. This configuration file provides information like 
  - What kind of input file we deal with?
  - Does it has header record? 
  - What are the delimiter(record as well as field)?
  - How many fields we deal with? 
  - In which order they structured in the file? 
  - What type of data does the filed holds?
  - Is there any storage limit expected? 
  - Is there any input format defined? (Applicable to date datatype)

and many more. 

Here is the config skeleton. 

```json
/* JSON to define input file layout */
{
	"layout-id": "",
	"layout-description": "",
	"layout-records-delimiter": "",
	"layout-records-header-row-flag": "",
	"layout-field-delimiter": "",
	"source-fields": [
		{
			"field-id": "",
			"field-description": "",
			"field-order": "",
			"field-datatype": "",
			"field-size": "",
			"field-format": ""
		}
	]
}
```