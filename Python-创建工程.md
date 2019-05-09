```
最终目录结构
test - controller
     - service
     - domain
     - db
     - venv
     - requirement.txt
     - app.py
     - setting.py
1. 创建一个工程路径
mkdir test
cd test
2. 创建一个虚拟环境的配置 
python3.7 -m venv ./venv
3. 进入虚拟环境
source venv/bin/activate
4. 安装想要的包
pip install
5. 生成requirement.txt
pip freeze > requirement.txt
6. 如果已经有现成的
pip install -r requirement.txt




