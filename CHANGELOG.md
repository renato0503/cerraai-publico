# Changelog

Todas as mudanças relevantes desta distribuição pública são registradas aqui.

## [1.1.0] - 2026-12-04

### Adicionado

- Instalador gráfico para Windows (`Cerra.AI-Setup.exe`) com escolha de pasta, seleção de perfil (Compacto/Completo), Modo Voz PT-BR, instalação automática do Ollama `0.40+` e suporte a instalação offline via pendrive (`modelos_offline\`).
- Modo Voz 100% offline em português: entrada por microfone (transcrição efêmera com `faster-whisper`) e resposta falada frase a frase via **Piper TTS** em CPU (0 MB de VRAM).
- Motor **System One (`tev1:0.8b`)** via Ollama `0.40+` para roteamento semântico e filtro de escopo calibrado (`0,4–0,5 s`), com fallback automático e cards ao vivo no `/metrics`.
- Segurança offline reforçada: bloqueio automático de requisições com cabeçalhos de proxy externo quando em modo offline.

## [1.0.0] - 2026-10-21

Primeira versão pública do Cerra.AI para Windows.

### Adicionado

- Executável único para Windows 10/11 64 bits, sem necessidade de instalação ou privilégios de administrador.
- Chat com modelos locais via Ollama, com streaming e roteamento automático de modelos.
- Base vetorial por workspace (ChromaDB) e respostas com citação dos trechos consultados.
- Workspaces de fábrica para Contabilidade, Oncologia e Advocacia Penal.
- Conversão local de PDF (texto e digitalizado), Word, Excel, PowerPoint, CSV, ODT, HTML, TXT/MD, imagens e áudio/vídeo.
- OCR local (RapidOCR) e transcrição local de áudio/vídeo (faster-whisper).
- Relatório LGPD e anonimização de textos e arquivos antes do processamento pelo modelo.
- Painel administrativo, auditoria local e monitor de desempenho.
- Instalador de modelos (`Cerra.AI-Instalar-Modelos.bat`) para uso offline após o primeiro download.
- Dados do usuário isolados em `%LOCALAPPDATA%\Cerra.AI`.

### Observações

- Esta distribuição não inclui modo remoto, login Firebase, túnel de acesso nem modelos sem filtro.
- O executável não possui assinatura digital comercial; confira o SHA-256 publicado na release.
