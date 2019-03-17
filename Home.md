1. To start this app run `py app.py`
2. Usage examples:
* Download content: to get content from url, use POST in REST client (for ex. I use [Insomnia](https://insomnia.rest/)) with input: `127.0.0.1:5000/api/[type of content you want: text or image]/[url from which you want to download it]
ex. for a text:
![img1](https://cdn1.imggmi.com/uploads/2019/3/17/646cc009241d98107935f7660a027a1b-full.jpg)
as an output we will get json with file name as a key and file location as a value
ex. for an image:
![img2](https://ibb.co/Vq7dPvt)

