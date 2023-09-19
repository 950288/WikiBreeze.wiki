![WikiBreeze交流群](https://img.shields.io/static/v1?label=WikiBreeze交流群&message=782668167&color=blue)

## 基础仓库配置(如果你已经完全了解官方提供的wiki模板且能正常在本地运行wiki，请忽略该部分)

(此处可以参考官方教程：https://tools.igem.org/wiki/gitlab-guide#accessing-gitlab)
按照如下步骤克隆仓库

```
git clone https://gitlab.igem.org/2023/xxx.git
cd xxx(your team name)
python3 -m venv venv
. venv/bin/activate # on Linux, MacOS; or
. venv\Scripts\activate # on Windows
pip install -r dependencies.txt
```

并运行`python app.py` or `py app.py`启动服务

![image](https://github.com/950288/WikiBreeze/assets/92421445/704f51a3-fb41-412d-ac60-0c0cebe71f8f)

此时你可以通过链接`http://127.0.0.1:8080`访问wiki页面

## Wikibreeze配置与使用(以iGEM官方使用的flask为例)

下载最新版Wikibreeze(👉[release](https://github.com/950288/WikiBreeze/releases))并解压至你的项目目录

![image](https://github.com/950288/WikiBreeze/assets/92421445/99830d9b-50d3-40af-a18a-2fe1e87d6b0d)

打开任意你想要编辑的网页文件并如图插入标签`<!-- WikiBreeze content start-->`(同一页面可插入多个不重名标签，如'test1','test2')：

![image](https://github.com/950288/WikiBreeze/assets/92421445/ff4eaace-60a1-4a59-8dd3-da27abc7d44f)

进入Wikibreeze文件夹，并在控制台(cmd 或 powershell)运行 WikiBreeze 可执行文件(上传图片功能默认不开启，如需开启请将WikibreezeData/config/config.json文件中 'uploadImage' 值设置为 true)

![Picture1](https://github.com/950288/WikiBreeze/assets/92421445/a82d2e80-d0c3-4f47-b5f7-75c65adc97eb)

团队成员可以在局域网(同一校园网或热点)内通过第二链接访问并编辑相应页面

```
Server started on port 5001
    Local:           http://127.0.0.1:5001/
    Network:         http://192.168.Xx.xx:5001/
```

![image](https://github.com/950288/WikiBreeze/assets/92421445/25834f1e-7aed-47ec-b1ac-206ac5fa28eb)

点击相应按钮进入编辑界面

![image](https://github.com/950288/WikiBreeze/assets/92421445/4a99a612-6f61-49c3-9ae7-5e7f5aeb4187)

编辑完成后保存退出。此时回到`python app.py`运行的控制台(不是运行Wikibreeze的控制台)，使用CTRL+C中断并重启`python .\app.py`，刷新浏览器页面即可查看更改的内容。(样式请自行添加，可以参考 [template.css](https://github.com/950288/WikiBreeze/blob/main/Template/template.css)).

![1686226252765](https://github.com/950288/WikiBreeze/assets/92421445/86aaf5e9-abec-4095-a462-1eebdaa43c53)

将`Wikibreeze/`加入.gitignore避免不必要的仓库占用(注意:`WikibreezeData/`文件夹用于储存配置文件与页面内容，请确保该文件夹中的所有文件随仓库一同同步)

![1686224748248](https://github.com/950288/WikiBreeze/assets/92421445/65a13ea6-7d07-49ef-8400-3b52b5c86105)

## gitlab仓库同步

项目目录运行以下代码将更改同步到gitlab
```
git add .
git commit -m "Edited xxx page"
git push
```

![image](https://github.com/950288/WikiBreeze/assets/92421445/8be4a3c2-8c49-41d5-928c-e12995dd5039)
待同步成功后，稍等片刻即查看云端页面所更改内容


## 注意

1. 每一次更改页面中插入的标签(`<!-- WikiBreeze xxxx start-->`)后需要重启Wikibreeze以更新编辑器(CTRL+C中断并重新执行`.\WikiBreeze.exe`)。
2. 其余配置与页面内容信息储存于`WikibreezeData`文件夹下，请确保该文件夹中内容与gitlab仓库保持同步。
3. 若网络条件变更请重启Wikibreeze，并通过新的链接进行局域网编辑。
