## UV steps 

1. Install uv

powershell : # On Windows.
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

2. Create venv with custom python version

uv venv --python 3.11  

3. Activate venv

.venv\Scripts\activate (cmd)

4. Set PATH for uv command to be accessable

set Path=C:\Users\ogety\.local\bin;%Path%

5. Install ipykernel module for jupyter notebook using uv and create a kernel

uv pip install ipykernel

python -m ipykernel install --user --name="vanillaRAGenv" --display-name="Python (vanillaRAGenv)"