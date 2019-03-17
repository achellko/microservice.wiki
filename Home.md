To start this app run `py app.py`  
Usage examples:  
1. **Download content:** to get content from url, use POST in REST client (for ex. I use [Insomnia](https://insomnia.rest/)) with input:  
  
`127.0.0.1:5000/api/[type of content you want: text or image]/[url from which you want to download it]`
    
ex. for a text:  
![](https://i.ibb.co/t8t3bGd/photo-2019-03-17-16-47-43.jpg)  
ex. for an image:  
![](https://i.ibb.co/z4y10Sr/photo-2019-03-17-16-50-21.jpg)  
As an output we will get json with file name as a key and file location as a value.    
2. **Delete an item**: to delete file, use DELETE method with input:   
  
`127.0.0.1:5000/api/[type of content you want to delete: text or image]/[file name]`  
  
![](https://i.ibb.co/6RBRsr7/photo-2019-03-17-17-18-01.jpg)  
3. **Update json**: to update json with the list of contents: for example, if some files are no longer present in system. Use PUT method.  
4. **Get json**: to see list of contents stored in json. Use GET method.  

