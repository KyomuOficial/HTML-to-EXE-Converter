# HTML → EXE Converter

<img width="1370" height="768" alt="image_5250e3c3" src="https://github.com/user-attachments/assets/716aa39e-0a7e-41c9-8467-7823084ec350" />


Aplicação desktop moderna e minimalista para converter arquivos HTML em executáveis Windows standalone (.exe).

## ✨ Funcionalidades

- **Interface moderna**: Tema escuro, bordas arredondadas, design minimalista usando CustomTkinter
- **Conversão simples**: Selecione o HTML, escolha a pasta de destino, defina o nome do app e converta
- **Wrapper nativo**: Usa `pywebview` para abrir o HTML em uma janela nativa Windows (sem barra de navegador)
- **Empacotamento standalone**: PyInstaller com `--onefile --noconsole` gera um único .exe limpo
- **Recursos embutidos**: Copia automaticamente CSS, JS, imagens e outros assets da pasta do HTML
- **Limpeza automática**: Remove arquivos temporários de build, deixando apenas o .exe final
- **Auto-compilação**: O próprio conversor pode ser compilado em .exe

## 📋 Pré-requisitos

- Python 3.8+
- Windows 10/11 (para gerar .exe Windows)

## 🚀 Instalação Rápida

```bash
# Clonar/entrar no diretório
cd html_to_exe_converter

# Criar ambiente virtual (recomendado)
python -m venv venv
venv\Scripts\activate

# Instalar dependências
pip install -r requirements.txt
```

## 🎯 Uso

### Como aplicação Python
```bash
python main.py
```

### Como executável standalone
```bash
# Compilar o próprio conversor
python build_converter.py

# O .exe estará em dist/HTML_to_EXE_Converter.exe
```

## 🖥️ Interface

A interface contém apenas 4 elementos essenciais:

1. **📄 Arquivo HTML de Entrada** - Botão/área para selecionar o .html (mostra nome do arquivo)
2. **📁 Pasta de Destino** - Botão para escolher onde salvar o .exe final
3. **✨ Nome do Aplicativo** - Campo opcional para título da janela e nome do .exe
4. **🚀 Converter para .exe** - Botão de destaque com barra de progresso e log em tempo real

## 🔧 Como Funciona (Bastidores)

```
HTML selecionado
      │
      ▼
┌─────────────────────────────────────┐
│  Pasta temporária                   │
│  ├── app.html (copiado)             │
│  ├── wrapper.py (gerado - pywebview)│
│  └── resources/ (CSS, JS, imagens)  │
└─────────────────────────────────────┘
      │
      ▼
PyInstaller --onefile --noconsole --add-data
      │
      ▼
┌─────────────────────────────────────┐
│  dist/app_name.exe (standalone)     │
└─────────────────────────────────────┘
      │
      ▼
Move para pasta de destino escolhida
Limpa pasta temporária automaticamente
```

## 📦 Wrapper Gerado (pywebview)

O wrapper Python gerado automaticamente:

```python
import webview

window = webview.create_window(
    title="Nome do App",
    url="app.html",  # HTML embutido no .exe
    width=1200,
    height=800,
    min_size=(800, 600),
    resizable=True,
    frameless=False,  # Janela nativa com bordas do Windows
    easy_drag=True,
    shadow=True
)
webview.start(debug=False)
```

## 📁 Estrutura do Projeto

```
html_to_exe_converter/
├── main.py                 # Aplicação principal (GUI + lógica de conversão)
├── build_converter.py      # Script para compilar o próprio conversor
├── requirements.txt        # Dependências Python
├── README.md              # Este arquivo
├── dist/                  # .exe do conversor (após build)
└── test_sample.html       # HTML de exemplo para testes
```

## 🧪 Testando

Use o arquivo `test_sample.html` incluído ou crie seu próprio HTML:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Meu App</title>
    <style>
        body { font-family: Segoe UI; background: #1a1a2e; color: #eee; padding: 40px; }
        h1 { color: #00d9ff; }
    </style>
</head>
<body>
    <h1>🎉 Funcionou!</h1>
    <p>Seu HTML rodando como app nativo Windows.</p>
    <script>console.log("JavaScript funcionando!");</script>
</body>
</html>
```

## ⚠️ Notas Importantes

- **Antivírus**: Alguns AVs podem flagrar .exe gerados por PyInstaller como falso positivo. Adicione à lista de exceções se necessário.
- **Tamanho**: O .exe final inclui Python runtime + pywebview + WebView2 (~15-25 MB base).
- **WebView2**: Requer Microsoft Edge WebView2 Runtime (já incluso no Windows 10/11 modernos).
- **Recursos**: Coloque CSS, JS, imagens na mesma pasta do HTML para serem embutidos automaticamente.

## 📄 Licença

<img width="1370" height="768" alt="image_32394b99" src="https://github.com/user-attachments/assets/9accdd62-4bf2-4730-a3c2-006ba4ba4b98" />


MIT License - Use livremente para projetos pessoais ou comerciais.

---

**Desenvolvido por** [KyomuOficial](https://github.com/KyomuOficial) ❤️

**Discord:** pepegaofc

**Desenvolvido com** ❤️ **usando** `CustomTkinter` + `pywebview` + `PyInstaller`
