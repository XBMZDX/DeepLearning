提交git

查看状态
git status
git add .
git commit -m "说明你改了什么"
git push

新项目新建uv
uv init 项目名 --python 3.11
升级uv
uv self update


项目更新github
新建项目
cd D:\
uv init myproj --python 3.11
cd myproj
uv add numpy
git add .
git commit -m "feat: initial commit"
git remote add origin https://github.com/XBMZDX/仓库名.git
git push -u origin main