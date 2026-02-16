# uv
install uv 

# 1. Ensure uv is installed (safe, user-only)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. Install Python 3.11 using uv
uv python install 3.11

# 3. Capture Python 3.11 path into variable
PY311=$(uv python find 3.11)

# 4. Go to project folder (change the path if needed)
cd ~/ealert-analytics

# 5. Remove any old environments
rm -rf .venv .uv uv.toml

# 6. Create clean venv using Python 3.11
$PY311 -m venv .venv

# 7. Activate the venv
source .venv/bin/activate

# 8. Upgrade pip inside the venv
pip install --upgrade pip setuptools wheel

# 9. Install your requirements
pip install -r requirements.txt

# 10. Final checks
python --version
pip list
