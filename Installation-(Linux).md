curl -LsSf https://astral.sh/uv/install.sh | sh

uv python install 3.12

uv init my_uv
cd my_uv
uv venv --python 3.12
source .venv/bin/activate
uv add pyaedt