# How to use Select2-Aurora
## It can take optionList to show.
### html
``` html
<select2-aurora [optionList]="items" name="countries" >
</select2-aurora>
```
### ts file
``` js
items: Array<AuroraSelectModel> = new Array<AuroraSelectModel>(); 
items.push(new AuroraSelectModel(1,'US');
items.push(new AuroraSelectModel(1,'Canada');
items.push(new AuroraSelectModel(1,'Mexico');
```
## It can take apiUrl to call a restful service to get data directly.
### html
``` html
<select2-aurora [apiUrl]="127.0.0.1:8000/api/membership/get/all/contries/" name="countries" >
</select2-aurora>
``` 
Remember to 127.0.0.1:8000/api/membership/get/all/countries/ service should return data in json and id, label must be return.
Response should like this:
``` 
[{
id: 1,
label: US
},
{
id: 2
label: Canada
}
,
{
id: 3
label: Mexico
}

]
```


