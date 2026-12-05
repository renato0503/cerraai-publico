# Cerra.AI

**Assistente corporativo 100% local para Windows.** Converse com os documentos da sua empresa sem enviar nada para a nuvem: modelos de linguagem no Ollama, base vetorial no seu computador e auditoria LGPD local.

[![Release](https://img.shields.io/github/v/release/renato0503/cerraai-publico?label=vers%C3%A3o&color=0f766e)](https://github.com/renato0503/cerraai-publico/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows)](#requisitos)
[![Offline](https://img.shields.io/badge/processamento-100%25%20local-0f766e)](#privacidade-e-lgpd)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

<p align="center">
  <img src="assets/logo_cerraai.png" alt="Cerra.AI" width="110">
</p>

<p align="center">
  <img src="assets/tela-chat.png" alt="Interface do Cerra.AI respondendo com base em um documento local" width="900">
</p>

## Download

O executável oficial está na página de **Releases**:

**[Baixar a versão mais recente](https://github.com/renato0503/cerraai-publico/releases/latest)**

| Arquivo | Para que serve |
| :--- | :--- |
| `Cerra.AI-Setup.exe` | Instalador gráfico oficial para Windows 64 bits (escolhe pasta, perfil de modelos, Modo Voz e instala o Ollama automaticamente). |
| `SHA256SUMS.txt` | Hash oficial do instalador, para conferir a integridade do download. |

> Este repositório distribui o **executável oficial**. O código-fonte não faz parte desta versão pública.

## O que ele faz

- **Responde com base nos seus documentos** — PDF (inclusive digitalizado), Word, Excel, PowerPoint, CSV, ODT, HTML, TXT/MD, imagens e áudio/vídeo são convertidos em texto e indexados localmente.
- **Workspaces isolados** — separe bases por setor ou assunto. Já vêm prontos os cenários de **Contabilidade**, **Oncologia** e **Advocacia Penal**, cada um com sua base de referência e limites éticos.
- **Privacidade por padrão** — nenhum documento, pergunta ou resposta sai do computador. Sem telemetria, sem login e sem nuvem.
- **LGPD na prática** — botões de **Relatório LGPD** e **Anonimizar**, que mascaram dados pessoais antes de qualquer processamento pelo modelo, além de trilha de auditoria local.
- **Modelos locais com roteamento automático e System One** — o aplicativo escolhe o modelo adequado para cada pergunta e mantém a conversa em streaming; com Ollama `0.40+`, o `tev1:0.8b` acelera o roteamento e o filtro de tema (`0,4–0,5 s`).
- **Modo Voz 100% offline em português** — fale pelo microfone (transcrição efêmera com `faster-whisper`) e ouça as respostas em português brasileiro com síntese local via **Piper TTS** em CPU (0 MB de VRAM), incluindo conversa frase a frase.
- **Painel administrativo e monitor de desempenho** — auditoria, gestão de documentos e métricas de tempo de resposta.
- **Aplicativo desktop nativo** — janela própria, sem precisar abrir navegador.

## Requisitos

| Item | Mínimo | Recomendado |
| :--- | :--- | :--- |
| Sistema | Windows 10 ou 11, 64 bits | Windows 11, 64 bits |
| Memória RAM | 8 GB | 16 GB ou mais |
| Espaço em disco | 10 GB livres | 20 GB livres |
| Placa de vídeo | Não obrigatória (roda na CPU) | NVIDIA com 8 GB de VRAM |
| Software | [Ollama para Windows](https://ollama.com/download/windows) | Ollama atualizado |

Não é necessário ter privilégios de administrador. O aplicativo usa a pasta do usuário para guardar dados.

## Instalação

### 1. Baixe e execute o instalador

Na página de [Releases](https://github.com/renato0503/cerraai-publico/releases/latest), baixe **`Cerra.AI-Setup.exe`** e dê um duplo clique.

Na primeira execução, o Windows pode exibir o aviso **"O Windows protegeu o seu PC"** porque o instalador ainda não tem assinatura digital comercial. Clique em **Mais informações** e depois em **Executar assim mesmo**. Se preferir, confira antes o hash SHA-256 do arquivo (veja [Integridade do download](#integridade-do-download)).

### 2. Escolha a pasta e os componentes

No assistente de instalação você escolhe:

- **Pasta de destino** (ex.: `D:\Cerra.AI` ou `%LOCALAPPDATA%\Cerra.AI`, sem precisar de privilégios de administrador);
- **Perfil de modelos de IA**:
  - **Compacto (~6 GB)** — recomendado para GPUs de até 8 GB (`nomic-embed-text`, `qwen2.5:1.5b`, `gemma3` e `tev1:0.8b`);
  - **Completo (~20,5 GB)** — adiciona `llama3.1:8b` e `gemma4` para análises mais profundas;
- **Modo Voz Offline em Português (~520 MB)** — Whisper `small` + voz Piper PT-BR;
- **Instalação/atualização automática do Ollama (`0.40+`)** e opção de salvar os modelos dentro da pasta escolhida.

> **Instalação via pendrive:** se houver uma pasta `modelos_offline\` ao lado do `Cerra.AI-Setup.exe`, o instalador copia os modelos direto dela sem precisar baixar da internet.

Depois da instalação dos modelos, **pode desligar a internet**: o Cerra.AI funciona 100% offline.

## Como usar

1. **Escolha o workspace** no topo da tela (por exemplo, *Contabilidade*) ou use o workspace padrão.
2. **Anexe documentos** pelo clipe na caixa de mensagem. O arquivo é convertido e indexado localmente.
3. **Faça a pergunta** normalmente. A resposta cita os trechos consultados.
4. Use **Relatório LGPD** para gerar um relatório com os dados pessoais mascarados, ou **Anonimizar** para mascarar um texto ou arquivo sem indexá-lo.
5. Na engrenagem **Modelo**, escolha entre o modo automático e um modelo específico.

### Formatos aceitos nos anexos

PDF com texto ou digitalizado (OCR), DOCX, XLSX, PPTX, CSV, ODT, HTML, TXT, MD, imagens (PNG, JPG e outras) e áudio/vídeo (transcrição local com Whisper).

### Atalhos úteis

| Atalho | Ação |
| :--- | :--- |
| `Enter` | Enviar a mensagem |
| `Shift + Enter` | Quebrar linha sem enviar |
| Botão de enviar durante a resposta | Interromper a geração |

## Privacidade e LGPD

- **Processamento local:** perguntas, documentos, embeddings e respostas ficam na sua máquina. O aplicativo não envia dados para servidores externos.
- **Sem cadastro:** o modo público é offline e usa o usuário local como administrador.
- **Sem telemetria:** não há coleta de uso, analytics ou rastreamento.
- **Auditoria:** as operações relevantes são registradas em `audit.log`, no próprio computador.
- **Controle sobre os documentos:** é possível remover um documento do workspace e apagar seus vetores pelo painel administrativo.
- **Modo remoto e Freedom Tier não fazem parte desta versão pública.** O acesso remoto via túnel, o login Firebase e os modelos sem filtro ficam desativados.

> O Cerra.AI é uma ferramenta de apoio. Respostas geradas por IA podem conter erros. Confira informações críticas antes de tomar decisões.

## Onde ficam os dados

| Conteúdo | Local |
| :--- | :--- |
| Conversas, bases vetoriais e configurações | `<pasta instalada>\data` (ou `%LOCALAPPDATA%\Cerra.AI\data` no executável avulso) |
| Logs e auditoria | `<pasta instalada>\logs` (ou `%LOCALAPPDATA%\Cerra.AI\logs`) |
| Modelos de IA | `<pasta instalada>\ollama_models` (se selecionado) ou pasta padrão do Ollama |

Para **fazer backup**, feche o aplicativo e copie as pastas `data` e `logs`.

Para **atualizar**, execute o novo `Cerra.AI-Setup.exe` apontando para a mesma pasta. Seus dados são preservados.

Para **desinstalar**, use o desinstalador do Windows em **Aplicativos Instalados**. Se quiser remover também os modelos do Ollama, use `ollama rm <modelo>`.

## Integridade do download

Cada release publica o arquivo `SHA256SUMS.txt`. Para conferir o instalador no Windows, abra o PowerShell na pasta do arquivo e execute:

```powershell
Get-FileHash .\Cerra.AI-Setup.exe -Algorithm SHA256
```

O hash exibido deve ser idêntico ao registrado no `SHA256SUMS.txt` da release.

## Solução de problemas

**O aplicativo abre, mas a IA não responde.**
Confirme que o Ollama está instalado (`ollama --version`). O Cerra.AI tenta iniciá-lo automaticamente; se não encontrar o programa, avise nas configurações ou reinstale o Ollama.

**Aparece a mensagem de que faltam modelos.**
Execute novamente o `Cerra.AI-Instalar-Modelos.bat`. O que já foi baixado não é baixado outra vez.

**A porta 5050 já está em uso.**
Feche outra instância do Cerra.AI ou o programa que estiver usando essa porta e abra o aplicativo novamente.

**O Windows ou o antivírus bloqueou o executável.**
Executáveis empacotados com PyInstaller às vezes são sinalizados por engano. Confira o SHA-256, permita o arquivo no antivírus e, se necessário, adicione a pasta do Cerra.AI às exceções.

**As respostas estão lentas.**
Verifique se o Ollama está usando a GPU. Em computadores sem GPU, o processamento ocorre na CPU e pode levar mais tempo. O monitor de desempenho mostra o tempo até a primeira palavra.

**Um PDF digitalizado não foi lido.**
O OCR é executado localmente e pode levar alguns segundos por página. Aguarde a conclusão do upload antes de perguntar.

## Tecnologia

O Cerra.AI combina componentes que rodam inteiramente na máquina do usuário:

- [Ollama](https://ollama.com/) para execução dos modelos de linguagem
- [ChromaDB](https://www.trychroma.com/) para a base vetorial por workspace
- FastAPI e Uvicorn no backend local
- SQLite para conversas e configurações
- pywebview para a janela desktop nativa
- RapidOCR, faster-whisper e Piper TTS para OCR, transcrição e síntese de voz 100% offline

## Escopo e limitações desta versão

- Disponível apenas para **Windows 64 bits**.
- Uso **individual e local**; esta versão não inclui compartilhamento remoto, login multiusuário nem túnel de acesso.
- Modelos sem filtro (Freedom Tier) não são distribuídos nem habilitados.
- O aplicativo não substitui orientação jurídica, contábil, médica ou de segurança da informação.

## Suporte

Encontrou um problema ou tem uma sugestão? Abra uma [issue](https://github.com/renato0503/cerraai-publico/issues) descrevendo:

- versão do Windows;
- versão do Cerra.AI (release baixada);
- o que você esperava e o que aconteceu;
- mensagem de erro, se houver.

Não anexe documentos com dados pessoais reais nas issues.

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE) e [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
