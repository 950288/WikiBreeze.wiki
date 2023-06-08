按照如下步骤克隆仓库
```
git clone https://gitlab.igem.org/2023/xxx.git
cd zjut-china
python3 -m venv venv
. venv/bin/activate # on Linux, MacOS; or
. venv\Scripts\activate # on Windows
pip install -r dependencies.txt
```
并启动服务
```
> python app.py
 * Serving Flask app 'app'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:8080
Press CTRL+C to quit
```

此时你可以通过链接`http://127.0.0.1:8080`访问wiki页面
下载最新版Wikibreeze👉[release](https://github.com/950288/WikiBreeze/releases)并解压至你的项目目录

![image](https://github.com/950288/WikiBreeze/assets/92421445/99830d9b-50d3-40af-a18a-2fe1e87d6b0d)
