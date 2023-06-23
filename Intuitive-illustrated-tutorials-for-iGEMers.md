You need to have a general understanding of how the default repository worked befor use this tool and read this tutorials  

## Wikibreeze configuration and usage    

Download the latest version of Wikibreeze(:point_right:[release](https://github.com/950288/WikiBreeze/releases)) and unzip it to your project directory>

![image](https://github.com/950288/WikiBreeze/assets/92421445/99830d9b-50d3-40af-a18a-2fe1e87d6b0d)  

Open any web page file you want to edit and insert the tag `<!-- WikiBreeze content start-->` as shown in the figure (you can insert multiple tags with different names on the same page, such as 'test1', 'test2'):

![image](https://github.com/950288/WikiBreeze/assets/92421445/ff4eaace-60a1-4a59-8dd3-da27abc7d44f)  

Enter the Wikibreeze folder and run the WikiBreeze executable file in the console (cmd or powershell)

![Picture1](https://github.com/950288/WikiBreeze/assets/92421445/a82d2e80-d0c3-4f47-b5f7-75c65adc97eb)

Team members can access and edit the corresponding pages via the second link on the LAN (the same campus network or hotspot)

```
Server started on port 5001
    Local:           http://127.0.0.1:5001/
    Network:         http://192.168.xx.xx:5001/
```
![image](https://github.com/950288/WikiBreeze/assets/92421445/25834f1e-7aed-47ec-b1ac-206ac5fa28eb)  

Click the corresponding button to enter the editing interface  

![image](https://github.com/950288/WikiBreeze/assets/92421445/4a99a612-6f61-49c3-9ae7-5e7f5aeb4187)  

After editing, save and exit. At this time, return to the console running `python app.py` (not the console running Wikibreeze), press CTRL+C to interrupt and restart `python .\app.py`, refresh the browser page to view the changed content. (Please add styles yourself, you can refer to [template.css](https://github.com/950288/WikiBreeze/blob/main/Template/template.css)>).    

Add `Wikibreeze/` to .gitignore to avoid unnecessary repository usage  

![1686224748248](https://github.com/950288/WikiBreeze/assets/92421445/65a13ea6-7d07-49ef-8400-3b52b5c86105)

## gitlab repository synchronization     

Run the following code in the project directory to synchronize changes to gitlab
 ```
git add . 
git commit -m "Edited xxx page" 
git push 
  ```

 ![image](https://github.com/950288/WikiBreeze/assets/92421445/8be4a3c2-8c49-41d5-928c-e12995dd5039)  
Wait a moment after the synchronization is successful, and you can view the changes to the page on the cloud.


## note   

1. After each change to the inserted tag in the page (`<!--WikiBreeze xxxx start-->`), Wikibreeze needs to be restarted to update the editor (press CTRL+C to interrupt and re-execute `.\WikiBreeze.exe`).  
2. The remaining configuration and page content information are stored in the `WikibreezeData` folder. Please ensure that the content in this folder is synchronized with the gitlab repository.  
3. If the network conditions change, please restart Wikibreeze and perform LAN editing through the new link.