# Image Downloader con Python y CustomTkinter

Aplicación simple hecha para practicar Python. Permite descargar imágenes desde cualquier página web usando una interfaz gráfica.

## 🖥️ Características

* Interfaz creada con **CustomTkinter**.
* Descarga automática de todas las imágenes encontradas en la URL ingresada.
* Muestra una imagen decorativa en la interfaz.

## 🚀 Cómo usar

1. Ejecuta el script.
2. Ingresa una URL.
3. Presiona **Descargar**.
4. Las imágenes se guardarán en la carpeta actual.

## 📦 Requisitos

```bash
pip install customtkinter pillow requests
sudo apt install wget
```

## 📚 Código principal

```python
import os, re, requests
import customtkinter as ctk
from PIL import Image

def ImageDownloader(url):
    response = requests.get(url)
    text = response.text
    p = r'<img.*?src="(.*?)"[^\>]+>'
    for i in re.findall(p, text):
        os.system(f"wget {i}")

ctk.set_appearance_mode("dark")
app = ctk.CTk()
app.title("Descargardor de imagenes")
app.geometry("700x500")
app.grid_columnconfigure(0, weight=1)
app.grid_rowconfigure(0, weight=1)

frm = ctk.CTkFrame(app)
frm.grid(padx=20, pady=20, sticky="nsew")
frm.grid_columnconfigure(0, weight=1)
frm.grid_columnconfigure(1, weight=1)

entrada = ctk.CTkEntry(frm, width=250)
entrada.grid(row=1, column=0, pady=2)

button = ctk.CTkButton(
    frm,
    text="Descargar",
    command=lambda: ImageDownloader(entrada.get())
)
button.grid(row=2, column=0)

title = ctk.CTkLabel(
    frm,
    text="App -- Image Downloader",
    font=("Arial", 14),
    text_color="white"
)
title.grid(row=0, column=0, pady=30, columnspan=2)

image = ctk.CTkImage(Image.open("image.png"), size=(250, 300))
image_label = ctk.CTkLabel(frm, image=image, text="")
image_label.grid(row=1, column=1, padx=10, pady=10, rowspan=2)

app.mainloop()
```

## 📄 Nota

Debes tener un archivo `image.png` en la misma carpeta del script.

## 📄 Licencia

Libre para usar y modificar.
