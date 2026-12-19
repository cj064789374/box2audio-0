# 1. 进入项目目录
cd D:\userFile\Desktop\yierbubu

# 2. 激活虚拟环境（等价于 source venv/bin/activate）
.\venv\Scripts\Activate.ps1

# 3. 设置 HuggingFace 镜像（等价于 export HF_ENDPOINT=...）
$env:HF_ENDPOINT="https://hf-mirror.com"

# 4. ★ 关键：让 localhost 绕过你机器上的代理，否则 gradio 自检 502
$env:NO_PROXY="localhost,127.0.0.1"

# 5. 启动
python app.py