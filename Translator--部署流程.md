## 启动Sakura服务
此处以使用[Sakura 启动器 GUI](https://books.fishhawk.top/forum/656d60530286f15e3384fcf8)本地部署为例  
确保Sakura服务器成功启动并监听http://0.0.0.0:8848/v1/chat/completions(端口自行根据情况修改)
![image](https://github.com/user-attachments/assets/4c1c5559-b9d5-4b7c-ba80-9ff4ea08ac01)  
## 启动翻译代理  
在Sakura模型启动后，修改proxy.py的TARGET_URL为Sakura地址  
`
TARGET_URL = "http://127.0.0.1:8848/v1/chat/completions"  # 转发的目标URL
`
在Translator++上安装ChatGPT插件
![image](https://github.com/user-attachments/assets/b77fc7e6-cb04-4efc-8488-203ac74224ac)
导入Translator++目录下的form.jsv，修改Target URL为proxy.py监听的端口
![image](https://github.com/user-attachments/assets/8d22f33a-25e8-4623-abf6-9604c41bdb88)

然后便可以开始翻译了
## 翻译效果
![image](https://github.com/user-attachments/assets/c5b59a99-81a3-4c8f-9a32-b517939b0a8c)
