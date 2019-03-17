1. To start this app run `py app.py`
2. Usage examples:
* Download content: to get content from url, use POST in REST client (for ex. I use [Insomnia](https://insomnia.rest/)) with input: `127.0.0.1:5000/api/[type of content you want: text or image]/[url from which you want to download it]
ex. for a text:
![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/0b/Cat_poster_1.jpg/260px-Cat_poster_1.jpg)
as an output we will get json with file name as a key and file location as a value
ex. for an image:
![img2](https://ibb.co/Vq7dPvt)

