# Componentes de terceiros

O `Cerra.AI.exe` inclui os componentes de código aberto abaixo, cada um sob sua própria licença. Agradecemos aos autores e às comunidades desses projetos.

| Componente | Uso no Cerra.AI | Licença |
| :--- | :--- | :--- |
| [Python](https://www.python.org) | ambiente de execução | PSF License |
| [FastAPI](https://fastapi.tiangolo.com) / [Starlette](https://www.starlette.io) | servidor local | MIT / BSD-3-Clause |
| [Uvicorn](https://www.uvicorn.org) | servidor local | BSD-3-Clause |
| [pywebview](https://pywebview.flowrl.com) | janela do aplicativo | BSD-3-Clause |
| [ChromaDB](https://www.trychroma.com) | base vetorial local | Apache-2.0 |
| [LangChain](https://www.langchain.com) | integração da base vetorial | MIT |
| [HTTPX](https://www.python-httpx.org) | comunicação com o Ollama | BSD-3-Clause |
| [pypdfium2](https://github.com/pypdfium2-team/pypdfium2) / [PDFium](https://pdfium.googlesource.com/pdfium/) | leitura de PDF | Apache-2.0 / BSD-3-Clause |
| [RapidOCR](https://github.com/RapidAI/RapidOCR) e modelos [PP-OCR](https://github.com/PaddlePaddle/PaddleOCR) | leitura de texto em imagens | Apache-2.0 |
| [ONNX Runtime](https://onnxruntime.ai) | execução dos modelos de OCR | MIT |
| [OpenCV](https://opencv.org) | tratamento de imagens | Apache-2.0 |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) / [CTranslate2](https://github.com/OpenNMT/CTranslate2) | transcrição de áudio | MIT |
| [Piper TTS](https://github.com/OHF-Voice/piper1-gpl) | síntese de voz offline | MIT / GPL-3.0 (espeak-ng) |
| [PySide6 / Qt](https://www.qt.io) (Linux) | janela do aplicativo no Linux | LGPL-3.0 |
| [PyAV](https://pyav.org) | decodificação de áudio e vídeo | BSD-3-Clause |
| [FFmpeg](https://ffmpeg.org) (incluído pelo PyAV) | decodificação de áudio e vídeo | LGPL-2.1-or-later |
| [python-docx](https://github.com/python-openxml/python-docx), [python-pptx](https://github.com/scanny/python-pptx), [openpyxl](https://openpyxl.readthedocs.io) | leitura de Word, PowerPoint e Excel | MIT |
| [NumPy](https://numpy.org) | cálculo numérico | BSD-3-Clause |
| [Inter](https://rsms.me/inter/) (fonte) | interface | SIL Open Font License 1.1 |

O FFmpeg é distribuído sob a LGPL. Seu código-fonte está disponível em [ffmpeg.org](https://ffmpeg.org/download.html).

**Não incluídos no executável**, baixados à parte pelo usuário:
- o [Ollama](https://ollama.com) (MIT);
- os modelos de IA (licenças definidas por seus autores: Gemma Terms of Use, Llama 3.1 Community License, Qwen e nomic-embed-text sob Apache-2.0);
- o modelo de transcrição Whisper (MIT) e a voz Piper PT-BR (MIT), baixados pelo instalador quando o Modo Voz é selecionado;
- modelos de decisão System One (ex.: `tev1:0.8b`, licença definida por seus autores).
