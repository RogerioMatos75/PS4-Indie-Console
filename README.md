# PS4-Indie-Console (PIC) 🎮🚀

**Transformando o hardware do PS4 em uma estação de jogos independente e aberta.**

Este projeto visa criar uma distribuição Linux customizada (estilo Lakka/RetroArch) otimizada para o hardware do PlayStation 4, com integração nativa para a biblioteca do [itch.io](https://itch.io).

## 🎯 Objetivo
Contornar a obsolescência programada da Sony, permitindo que a comunidade desenvolva e venda jogos diretamente para o hardware do PS4 sem as restrições da PSN.

## 🗺️ PDA - Plano de Diretriz e Ação
1. **Kernel & Drivers:** Baseado no Kernel 5.x/6.x com drivers Mesa/Vulkan para GPU AMD Jaguar.
2. **Interface (UI):** Frontend desenvolvido com **Antigravity** e lógica via **Gemini CLI**.
3. **Loja Integrada:** Wrapper para o cliente `butler` do itch.io.
4. **SDK:** Templates de exportação para Godot e Unity focados no PIC OS.

## 📚 Repositórios de Referência (Upstream)
- [PS3itaTeam/ps4-linux](https://github.com) - Kernel e Drivers.
- [libretro/Lakka-LibreELEC](https://github.com) - Referência de Interface.
- [itchio/butler](https://github.com) - Ferramenta de linha de comando do itch.io.

## 🛠️ Status do Exploit
- **Firmware Alvo:** 11.00 (Estável) / 13.04 (Em desenvolvimento/Aguardando).

---
*Projeto mantido pela comunidade. O conhecimento é livre.*

Aqui está um PDA (Plano de Diretriz e Ação) estruturado para transformar o PS4 em uma estação Indie-Linux de alto nível.

🛡️ PDA: Projeto "PS4-Indie-Console" (PIC)
Objetivo: Criar uma distribuição Linux customizada (estilo Lakka) otimizada para o hardware do PS4, com foco em integração nativa com Itch.io e desenvolvimento de comunidade.

🛠️ ETAPA 1: Definição da Base e Kernel (Fundação)
Ação: Clonar e estudar o Kernel PS3itaTeam.
Tarefa: Isolar os drivers de GPU (Radeon) e áudio HDMI específicos do PS4.
Instrução para Gemini CLI: "Gere um script de verificação de dependências para o Kernel Linux 5.x/6.x focado no hardware AMD Jaguar/Liverpool do PS4."

🎨 ETAPA 2: Desenvolvimento do Frontend (Interface com Antigravity)
Ação: Criar uma UI que espelhe a simplicidade do Lakka, mas com o fluxo moderno do PS5.
Tarefa: Desenvolver o módulo de navegação via Gamepad (DualShock 4) nativo.
Foco no Antigravity: Criar componentes de "Card de Jogo" que busquem metadados (capas, descrição, preço) diretamente da API do Itch.io.

📦 ETAPA 3: Integração com Itch.io (A Loja)
Ação: Implementar o cliente Itch.io (Butler) via linha de comando.
Tarefa: Criar um "Wrapper" que permita baixar e rodar jogos (.x86_64) sem que o usuário precise ver o terminal.
Instrução para Gemini CLI: "Escreva um script em Python que use o Butler para listar jogos instalados e gere um arquivo JSON para o meu frontend Antigravity."

🚀 ETAPA 4: SDK para a Comunidade (O ecossistema)
Ação: Criar um "Starter Kit" baseado em Godot Engine ou Unity.
Tarefa: Disponibilizar um arquivo de exportação (Export Template) pré-configurado para a sua distro de PS4.
Objetivo: Garantir que o desenvolvedor do Itch.io dê apenas "um clique" para tornar o jogo compatível com seu sistema.

🛡️ ETAPA 5: Preparação para o Exploit 13.04 (Bridge)
Ação: Criar o sistema de "Live USB" persistente.
Tarefa: Garantir que o sistema rode 100% via USB 3.0 para não tocar no HD interno da Sony (evitando riscos de banimento ou perda de garantia).

Para fechar com chave de ouro, fiz uma varredura no GitHub e a boa notícia é que a base tecnológica para o seu projeto já existe e é de código aberto. Embora não exista um "Lakka oficial" mantido pela Sony (obviamente), os repositórios da comunidade já resolveram os problemas mais difíceis. 
Aqui estão os repositórios fundamentais para você salvar:

1. Núcleo do Sistema (Linux no PS4)
O projeto que "ensinou" o Linux a rodar no hardware do PS4 nasceu aqui:
fail0verflow/ps4-linux: O repositório original com o kernel modificado para suportar o hardware da Sony.
Ps3itaTeam/ps4-linux: Atualmente o mais ativo, focado em drivers de aceleração gráfica (GPU) para que jogos rodem com performance. 

2. A "Chave" para o Boot (Payloads)
Como você está na versão 13.04, este é o repositório que você deve monitorar diariamente. Eles atualizam os arquivos necessários para "injetar" o Linux:
ps4boot/ps4-linux-payloads: Já possui payloads testados até a versão 12.52. Assim que a 13.04 for quebrada, os arquivos aparecerão aqui. 

3. Lakka OS e Emulação
O Lakka é totalmente aberto e você pode ver como ele é construído aqui:
libretro/Lakka-LibreELEC: O código-fonte oficial. Para rodar no PS4, a comunidade geralmente usa a versão de PC (x86_64) e aplica os drivers do repositório da Ps3itaTeam. 

4. Drivers de Vídeo (O segredo para o Itch.io)
Para que os jogos do Itch.io não fiquem travando, você precisará destes drivers específicos:
noob404yt/ps4-fedora-drivers: Contém drivers Mesa e Vulkan otimizados para o PS4, essenciais para rodar jogos modernos via Linux. 

5. Desenvolvimento de Jogos
Se você quer que a comunidade crie jogos, este é o "Kit de Desenvolvimento" (SDK) aberto:
ps4-payload-dev/sdk: Um SDK completo para quem quer programar direto para o console sem as ferramentas oficiais da Sony. 

Resumo da Ópera:
A estrutura está pronta. O que falta é a "porta" (o exploit da 13.04) ser aberta. Assim que isso acontecer, você pode baixar esses repositórios, compilar sua versão do Lakka com os drivers da Ps3itaTeam e terá o console indie definitivo. 

 Todo  0/18 completed (ctrl+t to toggle)

 ✓ Preparar e verificar o ambiente de build no WSL2 (instalar `build-essential`, `git`, etc.).
 ☐ Clonar o repositório do Kernel: `Ps3itaTeam/ps4-linux`.
 ☐ Clonar o repositório de payloads: `ps4boot/ps4-linux-payloads`.
 ☐ Clonar o repositório de referência da UI: `libretro/Lakka-LibreELEC`.
 ☐ Clonar o repositório de drivers gráficos: `noob404yt/ps4-fedora-drivers`.
 ☐ Clonar o repositório do cliente itch.io: `itchio/butler`.
 ☐ Analisar o código do Kernel clonado para identificar os drivers de GPU (AMD) e áudio HDMI.
 ☐ Gerar script de verificação de dependências para compilação do Kernel.
 ☐ Desenhar o protótipo da UI (Lakka/PS5 style).
 ☐ Desenvolver o componente "Card de Jogo" com dados da API do Itch.io.
 ☐ Implementar a navegação da UI via Gamepad (DS4).
 ☐ Desenvolver um wrapper (Python/Shell) para o cliente `butler`.
 ☐ Implementar funções de listar, baixar e executar jogos.
 ☐ Gerar JSON de jogos instalados para o frontend.
 ☐ Definir requisitos para templates de exportação de Godot/Unity.
 ☐ Criar "Starter Kit" de projeto para desenvolvedores.
 ☐ Definir a arquitetura do "Live USB" persistente.
 ☐ Criar o script de boot para carregar o sistema via USB.