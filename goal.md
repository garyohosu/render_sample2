# Goal
Flask アプリを一から作成し、Render にデプロイできる状態にする。  
ルート `/` にアクセスしたら、`templates/index.html` をレンダリングして「こんにちは、Render + Flask (HTML)!」を表示する。  

# Steps
1. 空のリポジトリに Flask プロジェクトを初期化する。
2. 必要なファイルをすべて作成する：
   - `app.py`
   - `requirements.txt`
   - `Procfile`
   - `templates/index.html`
3. git にコミットして GitHub に push する。
4. Render で自動ビルド & デプロイが行われ、Web ページが表示されることを確認する。

# Files to Create

## app.py
```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def hello():
    return render_template("index.html")

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

## requirements.txt
```
Flask==3.0.0
gunicorn
```

## Procfile
```
web: gunicorn app:app
```

## templates/index.html
```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>Flask Render Sample</title>
</head>
<body>
    <h1>こんにちは、Render + Flask (HTML)!</h1>
    <p>これは Flask のテンプレートから表示しています。</p>
</body>
</html>
```

# Git Commands
```bash
git init
git add .
git commit -m "Initial Flask app with HTML template"
git branch -M main
git remote add origin git@github.com:<USERNAME>/<REPO>.git
git push -u origin main
```

# Expected Result
Render がリポジトリを自動ビルドし、  
ブラウザで `https://<your-app>.onrender.com/` を開くと以下の画面が表示される：  

```
こんにちは、Render + Flask (HTML)!
これは Flask のテンプレートから表示しています。
```

