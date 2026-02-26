# Python + Jupyter 環境構築手順（Mac M1 / Windows）

JSON / CSV データ処理用の Python + Jupyter 環境構築手順。

---

# 1. Mac (M1 / Apple Silicon)

## 1-1. Homebrew インストール（未導入の場合）

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew -v
```

---

## 1-2. pyenv インストール

```bash
brew install pyenv
```

`.zshrc` に追記：

```bash
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init -)"' >> ~/.zshrc
source ~/.zshrc
```

確認：

```bash
pyenv -v
```

---

## 1-3. Python インストール

依存パッケージ：

```bash
brew install openssl@3 readline sqlite3 xz zlib tcl-tk
```

Pythonインストール（例: 3.12.2）：

```bash
pyenv install 3.12.2
pyenv global 3.12.2
python -V
```

---

## 1-4. プロジェクト作成

```bash
mkdir data-project
cd data-project
python -m venv .venv
source .venv/bin/activate
```

pip更新：

```bash
pip install -U pip setuptools wheel
```

---

## 1-5. 必要ライブラリインストール

```bash
pip install jupyterlab pandas polars pyarrow
```

---

## 1-6. Jupyter 起動

```bash
jupyter lab
```

停止：

```
Ctrl + C
```

---

# 2. Windows

## 2-1. Python インストール

公式サイトからダウンロード：

https://www.python.org/

※ インストール時に  
☑ Add Python to PATH を必ずチェック

確認：

```powershell
python --version
```

---

## 2-2. プロジェクト作成

```powershell
mkdir data-project
cd data-project
python -m venv .venv
```

仮想環境有効化：

```powershell
.venv\Scripts\activate
```

---

## 2-3. ライブラリインストール

```powershell
pip install -U pip setuptools wheel
pip install jupyterlab pandas polars pyarrow
```

---

## 2-4. Jupyter 起動

```powershell
jupyter lab
```

---

# 3. 環境の再現方法（推奨）

現在の環境を保存：

```bash
pip freeze > requirements.txt
```

別環境で再現：

```bash
pip install -r requirements.txt
```

---

# 4. JSON / CSV 読み込み例

## CSV

```python
import pandas as pd

df = pd.read_csv("data.csv")
df.head()
```

## JSON（配列形式）

```python
df = pd.read_json("data.json")
```

## JSON Lines（1行1レコード）

```python
df = pd.read_json("data.jsonl", lines=True)
```

---

# 推奨構成

- Python 3.12系
- 仮想環境（venv）
- pandas
- polars（高速処理用）
- pyarrow（高速入出力）
- JupyterLab

---

# 備考

- Mac と Windows で仮想環境の有効化コマンドが異なる
- 本番バッチ処理は .py スクリプト推奨
- データ探索・試行錯誤は Jupyter 推奨