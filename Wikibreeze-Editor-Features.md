Most of these feature configurations are listed under `WikibreezeData/config/editorConfig.json`

## Table with note

This feature enable users to insert a table with note.

you can enable this feature by modifying these two cofigure on `WikibreezeData/config/editorConfig.json`.
```
"otherConfigurations":{
    ...
    "tablePro": "true",
    "tableMustContainNote": "false"
    ...
}
```

## Image with note

This feature enable users to insert a picture with note.

you can enable this feature by modifying these two cofigure on `WikibreezeData/config/editorConfig.json`.
```
"otherConfigurations":{
    ...
    "imagePro": "true",
    "imageMustContainNote": "false"
    ...
}
```

## Custom element tags

This feature allows you to customize the tag names of HTML elements. For example, you can rename the <p> tag to <block>.
You can configure custom tag names by modifying the "tag" properties in WikibreezeData/config/editorConfig.json. For example:
```
"paragraph": {
    "HTMLAttributes": {},  
    "tag": "block"
}
```
So by updating "tag" to "block", you'll be using <block> instead of <div>. This allows flexible customization of HTML markup.
The following option names can be modified
```
doc 
paragraph
note
text
bold 
italic
subscript
superscript
code    
codeBlock
underline
heading  
bulletList
listItem
image   
ImagePro
link
hardBreak
textAlign
table
TablePro
tableRow
tableHeader 
tableCell
strike
history
gapCursor
```

