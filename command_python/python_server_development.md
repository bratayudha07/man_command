# 🐍 Panduan Lengkap Command Python

> **Dokumentasi komprehensif untuk menguasai command-line Python dari dasar hingga mahir**

---

## 📋 Daftar Isi

1. [Dasar-Dasar Python Command](#dasar-dasar)
2. [Menjalankan File Python](#menjalankan-file)
3. [Python Interactive Mode](#interactive-mode)
4. [Module & Package Management](#module-package)
5. [Server Development](#server-development)
6. [Virtual Environment](#virtual-environment)
7. [Debugging & Testing](#debugging-testing)
8. [Command Lanjutan](#command-lanjutan)

---

## 🎯 Dasar-Dasar Python Command {#dasar-dasar}

### Mengecek Versi Python

```bash
python --version
python -V
python3 --version
```

**Output contoh:**
```
Python 3.11.5
```

### Menampilkan Help

```bash
python --help
python -h
```

### Menjalankan Command Langsung

```bash
python -c "print('Hello World')"
python -c "import sys; print(sys.version)"
```

**Contoh praktis:**
```bash
# Menghitung matematika
python -c "print(5 * 7 + 3)"

# Mengecek path Python
python -c "import sys; print('\n'.join(sys.path))"
```

---

## 📂 Menjalankan File Python {#menjalankan-file}

### Basic Execution

```bash
# Menjalankan file Python
python script.py
python3 script.py

# Dengan argument
python script.py arg1 arg2 arg3

# Contoh praktis
python calculator.py 10 20 add
```

### Menjalankan Module sebagai Script

```bash
python -m module_name

# Contoh praktis
python -m http.server 8000
python -m json.tool file.json
python -m pip install package_name
```

### Menjalankan dengan Options

```bash
# Unbuffered output (real-time)
python -u script.py

# Verbose mode
python -v script.py

# Optimized mode (tanpa __debug__)
python -O script.py

# Ignore environment variables
python -E script.py
```

---

## 🌐 Server Development {#server-development}

### HTTP Server untuk File HTML/Static

#### **Metode 1: Python HTTP Server (Termux/Linux/Mac/Windows)**

```bash
# Python 3
python -m http.server 8000

# Dengan binding ke IP spesifik
python -m http.server 8000 --bind 127.0.0.1

# Dengan directory khusus
python -m http.server 8000 --directory /path/to/folder

# Python 2 (legacy)
python -m SimpleHTTPServer 8000
```

**Cara menggunakan:**

1. Buka terminal/termux
2. Navigate ke folder yang berisi file HTML
   ```bash
   cd /path/to/your/html/files
   ```
3. Jalankan server
   ```bash
   python -m http.server 8000
   ```
4. Buka browser dan akses:
   - `http://localhost:8000`
   - `http://127.0.0.1:8000`
   - Atau IP device Anda: `http://192.168.x.x:8000`

**Output:**
```
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
```

#### **Metode 2: Custom Server dengan Script**

Buat file `server.py`:

```python
#!/usr/bin/env python3
import http.server
import socketserver
import os

PORT = 8080
DIRECTORY = "."

class MyHTTPRequestHandler(http.server.SimpleHTTPRequestHandler):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, directory=DIRECTORY, **kwargs)

with socketserver.TCPServer(("", PORT), MyHTTPRequestHandler) as httpd:
    print(f"Server berjalan di http://localhost:{PORT}")
    print(f"Directory: {os.path.abspath(DIRECTORY)}")
    print("Tekan Ctrl+C untuk stop")
    httpd.serve_forever()
```

Jalankan:
```bash
python server.py
```

---

## 📝 Menjalankan File Markdown di Browser {#markdown-browser}

### **Metode 1: Konversi MD ke HTML dengan Python**

#### Install Package yang Diperlukan

```bash
pip install markdown
# Atau dengan styling
pip install markdown python-markdown-math
```

#### Buat Script Converter (`md_to_html.py`)

```python
#!/usr/bin/env python3
import markdown
import sys
import os

def convert_md_to_html(md_file, output_file=None):
    """Convert Markdown file to HTML with beautiful styling"""
    
    # Baca file markdown
    with open(md_file, 'r', encoding='utf-8') as f:
        md_content = f.read()
    
    # Konversi ke HTML
    html_content = markdown.markdown(
        md_content,
        extensions=['extra', 'codehilite', 'toc', 'tables']
    )
    
    # Template HTML dengan styling
    html_template = f"""<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Markdown Preview</title>
    <style>
        * {{
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }}
        body {{
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            line-height: 1.6;
            color: #333;
            background: #f5f5f5;
            padding: 20px;
        }}
        .container {{
            max-width: 900px;
            margin: 0 auto;
            background: white;
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }}
        h1, h2, h3, h4, h5, h6 {{
            margin-top: 24px;
            margin-bottom: 16px;
            font-weight: 600;
            line-height: 1.25;
        }}
        h1 {{ font-size: 2em; border-bottom: 2px solid #eee; padding-bottom: 10px; }}
        h2 {{ font-size: 1.5em; border-bottom: 1px solid #eee; padding-bottom: 8px; }}
        h3 {{ font-size: 1.25em; }}
        p {{ margin-bottom: 16px; }}
        code {{
            background: #f4f4f4;
            padding: 2px 6px;
            border-radius: 3px;
            font-family: 'Courier New', Courier, monospace;
            font-size: 0.9em;
        }}
        pre {{
            background: #2d2d2d;
            color: #f8f8f2;
            padding: 16px;
            border-radius: 6px;
            overflow-x: auto;
            margin: 16px 0;
        }}
        pre code {{
            background: none;
            color: inherit;
            padding: 0;
        }}
        a {{
            color: #0366d6;
            text-decoration: none;
        }}
        a:hover {{
            text-decoration: underline;
        }}
        blockquote {{
            border-left: 4px solid #ddd;
            padding-left: 16px;
            margin: 16px 0;
            color: #666;
            font-style: italic;
        }}
        table {{
            border-collapse: collapse;
            width: 100%;
            margin: 16px 0;
        }}
        th, td {{
            border: 1px solid #ddd;
            padding: 12px;
            text-align: left;
        }}
        th {{
            background: #f6f8fa;
            font-weight: 600;
        }}
        ul, ol {{
            margin: 16px 0;
            padding-left: 32px;
        }}
        li {{
            margin: 8px 0;
        }}
        hr {{
            border: none;
            border-top: 2px solid #eee;
            margin: 24px 0;
        }}
    </style>
</head>
<body>
    <div class="container">
        {html_content}
    </div>
</body>
</html>"""
    
    # Tentukan output file
    if output_file is None:
        output_file = os.path.splitext(md_file)[0] + '.html'
    
    # Simpan HTML
    with open(output_file, 'w', encoding='utf-8') as f:
        f.write(html_template)
    
    print(f"✅ Berhasil convert: {md_file} → {output_file}")
    return output_file

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: python md_to_html.py file.md [output.html]")
        sys.exit(1)
    
    md_file = sys.argv[1]
    output_file = sys.argv[2] if len(sys.argv) > 2 else None
    
    convert_md_to_html(md_file, output_file)
```

#### Cara Menggunakan

```bash
# Convert markdown ke HTML
python md_to_html.py readme.md

# Dengan output file custom
python md_to_html.py readme.md output.html

# Convert dan langsung buka di browser
python md_to_html.py readme.md && python -m http.server 8000
```

### **Metode 2: Live Preview dengan Auto-Reload**

#### Install Package

```bash
pip install markdown watchdog
```

#### Buat Script Live Server (`md_server.py`)

```python
#!/usr/bin/env python3
import http.server
import socketserver
import markdown
import os
import sys
from pathlib import Path
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler

PORT = 8000
MD_FILE = "readme.md"

class MarkdownHandler(http.server.SimpleHTTPRequestHandler):
    def do_GET(self):
        if self.path == '/' or self.path == '/index.html':
            self.send_response(200)
            self.send_header('Content-type', 'text/html')
            self.end_headers()
            
            # Baca dan convert markdown
            with open(MD_FILE, 'r', encoding='utf-8') as f:
                md_content = f.read()
            
            html_content = markdown.markdown(
                md_content,
                extensions=['extra', 'codehilite', 'toc', 'tables']
            )
            
            # Template dengan auto-reload
            html = f"""<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Markdown Live Preview</title>
    <style>
        body {{
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            max-width: 900px;
            margin: 0 auto;
            padding: 40px 20px;
            line-height: 1.6;
        }}
        code {{
            background: #f4f4f4;
            padding: 2px 6px;
            border-radius: 3px;
        }}
        pre {{
            background: #2d2d2d;
            color: #f8f8f2;
            padding: 16px;
            border-radius: 6px;
            overflow-x: auto;
        }}
    </style>
    <script>
        // Auto-reload setiap 2 detik
        setInterval(() => location.reload(), 2000);
    </script>
</head>
<body>
    {html_content}
</body>
</html>"""
            
            self.wfile.write(html.encode())
        else:
            super().do_GET()

if __name__ == "__main__":
    if len(sys.argv) > 1:
        MD_FILE = sys.argv[1]
    
    print(f"📝 Live Markdown Preview")
    print(f"File: {MD_FILE}")
    print(f"Server: http://localhost:{PORT}")
    print("Tekan Ctrl+C untuk stop")
    
    with socketserver.TCPServer(("", PORT), MarkdownHandler) as httpd:
        httpd.serve_forever()
```

#### Jalankan

```bash
python md_server.py readme.md
```

### **Metode 3: One-Liner untuk Quick Preview**

```bash
# Convert dan buka langsung
python -c "import markdown; open('output.html','w').write('<!DOCTYPE html><html><head><meta charset=\"UTF-8\"><style>body{max-width:800px;margin:40px auto;font-family:sans-serif;line-height:1.6;padding:0 20px}</style></head><body>'+markdown.markdown(open('readme.md').read(),extensions=['extra','tables'])+'</body></html>')" && python -m http.server 8000
```

---

## 🔄 Interactive Mode {#interactive-mode}

### Python Shell

```bash
# Masuk ke interactive mode
python
python3

# Dengan startup script
python -i script.py

# IPython (lebih advanced)
pip install ipython
ipython
```

**Contoh penggunaan:**
```python
>>> print("Hello World")
Hello World
>>> x = 10
>>> y = 20
>>> x + y
30
>>> exit()
```

### Python REPL Tricks

```bash
# Akses hasil terakhir
>>> 5 + 5
10
>>> _ * 2
20

# Import otomatis
>>> import math
>>> math.pi
3.141592653589793
```

---

## 📦 Module & Package Management {#module-package}

### Pip Commands

```bash
# Install package
pip install package_name
pip install package_name==1.2.3
pip install package_name>=1.0.0

# Install dari requirements.txt
pip install -r requirements.txt

# Uninstall
pip uninstall package_name

# List installed packages
pip list
pip freeze

# Show package info
pip show package_name

# Search package
pip search package_name

# Upgrade package
pip install --upgrade package_name
pip install -U package_name

# Install dari GitHub
pip install git+https://github.com/user/repo.git
```

### Generate Requirements

```bash
# Export semua package
pip freeze > requirements.txt

# Export hanya yang terinstall langsung (tanpa dependencies)
pip list --format=freeze > requirements.txt
```

---

## 🔧 Virtual Environment {#virtual-environment}

### Membuat Virtual Environment

```bash
# Dengan venv (built-in Python 3)
python -m venv myenv
python -m venv venv
python3 -m venv env

# Dengan virtualenv
pip install virtualenv
virtualenv myenv
```

### Aktivasi Virtual Environment

```bash
# Linux/Mac/Termux
source myenv/bin/activate

# Windows
myenv\Scripts\activate

# Windows PowerShell
myenv\Scripts\Activate.ps1
```

### Deaktivasi

```bash
deactivate
```

### Contoh Workflow Lengkap

```bash
# 1. Buat project
mkdir my_project
cd my_project

# 2. Buat virtual environment
python -m venv venv

# 3. Aktivasi
source venv/bin/activate  # Linux/Mac/Termux

# 4. Install packages
pip install flask requests pandas

# 5. Simpan dependencies
pip freeze > requirements.txt

# 6. Deaktivasi ketika selesai
deactivate

# 7. Next time, install dari requirements
source venv/bin/activate
pip install -r requirements.txt
```

---

## 🐛 Debugging & Testing {#debugging-testing}

### Python Debugger (pdb)

```bash
# Menjalankan dengan debugger
python -m pdb script.py
```

**Contoh script dengan breakpoint:**

```python
import pdb

def calculate(x, y):
    pdb.set_trace()  # Breakpoint
    result = x + y
    return result

print(calculate(10, 20))
```

**PDB Commands:**
- `n` (next): Eksekusi baris berikutnya
- `c` (continue): Lanjut eksekusi sampai breakpoint
- `s` (step): Step into function
- `l` (list): Tampilkan kode
- `p variable`: Print variable
- `q` (quit): Keluar dari debugger

### Testing dengan unittest

```bash
# Menjalankan semua test
python -m unittest discover

# Menjalankan file test spesifik
python -m unittest test_module.py

# Menjalankan test class spesifik
python -m unittest test_module.TestClass

# Menjalankan test method spesifik
python -m unittest test_module.TestClass.test_method

# Dengan verbose
python -m unittest -v test_module.py
```

### Testing dengan pytest

```bash
# Install pytest
pip install pytest

# Jalankan semua test
pytest

# File spesifik
pytest test_file.py

# Dengan output verbose
pytest -v

# Dengan coverage
pip install pytest-cov
pytest --cov=mymodule tests/
```

---

## 🚀 Command Lanjutan {#command-lanjutan}

### Profiling & Optimization

```bash
# cProfile - Profile performance
python -m cProfile script.py
python -m cProfile -s cumulative script.py

# timeit - Measure execution time
python -m timeit "'-'.join(str(n) for n in range(100))"
python -m timeit -s "import math" "math.sqrt(2)"
```

### Code Formatting & Linting

```bash
# Black - Code formatter
pip install black
black script.py
black --check script.py

# Flake8 - Linter
pip install flake8
flake8 script.py

# Pylint - Static analyzer
pip install pylint
pylint script.py

# isort - Import sorter
pip install isort
isort script.py
```

### JSON Tools

```bash
# Pretty print JSON
python -m json.tool file.json
python -m json.tool file.json output.json

# Validate JSON
python -m json.tool file.json > /dev/null

# Format JSON dari stdin
echo '{"name":"John","age":30}' | python -m json.tool
```

### Zip & Tar Operations

```bash
# Membuat zip
python -m zipfile -c archive.zip file1.py file2.py

# Extract zip
python -m zipfile -e archive.zip destination/

# List isi zip
python -m zipfile -l archive.zip

# Test zip
python -m zipfile -t archive.zip
```

### webbrowser Module

```bash
# Buka URL di browser default
python -m webbrowser "https://www.google.com"

# Buka file HTML lokal
python -m webbrowser -t file:///path/to/file.html
```

### Base64 Encoding/Decoding

```bash
# Encode
echo "Hello World" | python -m base64

# Decode
echo "SGVsbG8gV29ybGQK" | python -m base64 -d
```

### Calendar Module

```bash
# Tampilkan kalender bulan ini
python -m calendar

# Kalender tahun tertentu
python -m calendar 2025

# Bulan tertentu
python -m calendar 2025 12
```

---

## 📱 Tips untuk Termux

### Setup Python di Termux

```bash
# Update package
pkg update && pkg upgrade

# Install Python
pkg install python

# Install pip
pkg install python-pip

# Install compiler untuk package tertentu
pkg install clang
pkg install build-essential

# Install git (untuk clone repo)
pkg install git
```

### Menjalankan Server di Termux

```bash
# HTTP Server
python -m http.server 8000

# Akses dari device lain di jaringan yang sama
# 1. Cek IP Termux
ip addr show

# 2. Jalankan server
python -m http.server 8000 --bind 0.0.0.0

# 3. Akses dari device lain
# http://IP_TERMUX:8000
```

### Tips Port untuk Termux

```bash
# Gunakan port > 1024 (tidak perlu root)
python -m http.server 8000  # ✅ OK
python -m http.server 80    # ❌ Perlu root
```

---

## 🎓 Workflow Examples

### Contoh 1: Quick Web Development

```bash
# 1. Setup project
mkdir my_website
cd my_website

# 2. Buat file HTML
cat > index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>
    <h1>Hello World!</h1>
</body>
</html>
EOF

# 3. Jalankan server
python -m http.server 8000

# 4. Buka browser: http://localhost:8000
```

### Contoh 2: Markdown Documentation Workflow

```bash
# 1. Buat file markdown
cat > documentation.md << 'EOF'
# My Project

## Features
- Feature 1
- Feature 2

## Installation
```bash
pip install mypackage
```
EOF

# 2. Convert ke HTML dengan styling
python md_to_html.py documentation.md

# 3. Jalankan server untuk preview
python -m http.server 8000

# 4. Buka: http://localhost:8000/documentation.html
```

### Contoh 3: Full Development Setup

```bash
# 1. Buat project structure
mkdir -p my_project/{src,tests,docs}
cd my_project

# 2. Setup virtual environment
python -m venv venv
source venv/bin/activate

# 3. Install development tools
pip install black flake8 pytest

# 4. Buat requirements
pip freeze > requirements.txt

# 5. Run tests
pytest tests/

# 6. Format code
black src/

# 7. Check code quality
flake8 src/
```

---

## 📚 Referensi Cepat

### Command Paling Sering Digunakan

| Command | Fungsi |
|---------|--------|
| `python script.py` | Jalankan script Python |
| `python -m http.server 8000` | Start HTTP server |
| `python -m venv venv` | Buat virtual environment |
| `pip install package` | Install package |
| `pip freeze > requirements.txt` | Export dependencies |
| `python -m pip install -r requirements.txt` | Install dari requirements |
| `python -c "code"` | Execute Python code langsung |
| `python -i script.py` | Interactive mode setelah script |

### Keyboard Shortcuts di Python Shell

| Shortcut | Fungsi |
|----------|--------|
| `Ctrl+D` atau `exit()` | Keluar dari shell |
| `Ctrl+C` | Interrupt eksekusi |
| `Ctrl+L` | Clear screen |
| `↑` / `↓` | Navigate history |
| `Tab` | Auto-completion |

---

## 🔗 Resources Tambahan

- **Dokumentasi Resmi**: [docs.python.org](https://docs.python.org)
- **PyPI**: [pypi.org](https://pypi.org)
- **Python Package Index**: Cari package di [pypi.org](https://pypi.org)
- **Real Python**: Tutorial mendalam di [realpython.com](https://realpython.com)

---

**💡 Tips Terakhir:**

1. Gunakan `python --help` untuk melihat semua opsi
2. Gunakan `python -m module_name --help` untuk help module spesifik
3. Selalu gunakan virtual environment untuk project
4. Simpan dependencies di `requirements.txt`
5. Untuk Termux: gunakan port > 1024
6. Test server dengan `curl localhost:8000` sebelum akses browser

---

*Dokumentasi ini dibuat untuk membantu developer Python di semua level, dari pemula hingga advanced. Simpan sebagai referensi!*
