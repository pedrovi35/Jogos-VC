# 🎮 Jogos de Visão Computacional

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-FF6F00?style=for-the-badge&logo=google&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-FF6F00?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

**Uma coleção incrível de jogos interativos que utilizam visão computacional e inteligência artificial para criar experiências únicas e imersivas!**

[Características](#-características) • [Instalação](#-instalação) • [Como Usar](#-como-usar) • [Jogos Disponíveis](#-jogos-disponíveis) • [Tecnologias](#-tecnologias)

---

![Preview](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![Desktop Only](https://img.shields.io/badge/Desktop%20Only-Desktop%20App-orange?style=for-the-badge)

</div>

---

> ⚠️ **IMPORTANTE:** Este projeto **funciona apenas em ambiente desktop** e **não pode ser feito deploy online** devido às limitações do Pygame, que requer acesso direto ao hardware gráfico do sistema. Os jogos devem ser executados localmente no seu computador. Veja mais detalhes na seção [Limitações](#️-limitações-e-considerações-importantes).

---

## 📋 Índice

- [📖 Sobre o Projeto](#-sobre-o-projeto)
- [✨ Características](#-características)
- [🎯 Jogos Disponíveis](#-jogos-disponíveis)
- [🚀 Instalação](#-instalação)
- [💻 Como Usar](#-como-usar)
- [🛠️ Tecnologias Utilizadas](#️-tecnologias-utilizadas)
- [📁 Estrutura do Projeto](#-estrutura-do-projeto)
- [⚙️ Requisitos do Sistema](#️-requisitos-do-sistema)
- [⚠️ Limitações e Considerações Importantes](#️-limitações-e-considerações-importantes)
- [🎮 Detalhes dos Jogos](#-detalhes-dos-jogos)
- [🤝 Contribuindo](#-contribuindo)
- [📝 Licença](#-licença)

---

## 📖 Sobre o Projeto

Este projeto apresenta uma **coleção revolucionária de jogos** que combina **visão computacional** com **inteligência artificial** para criar experiências de jogabilidade totalmente novas e intuitivas. 

Utilizando tecnologias de ponta como **MediaPipe** para detecção de gestos e poses, **OpenCV** para processamento de imagens em tempo real, e **Pygame** para renderização gráfica, estes jogos transformam sua webcam em um dispositivo de controle avançado, permitindo que você **jogue usando apenas seus movimentos corporais**.

### 🎯 Objetivo

Democratizar o acesso à tecnologia de visão computacional através de jogos divertidos e interativos, mostrando o potencial da IA em criar experiências imersivas e acessíveis.

---

## ✨ Características

### 🎨 Design e Interface
- ✨ **Interface moderna e intuitiva** com gradientes e efeitos visuais
- 🎯 **Menu centralizado** em Streamlit para fácil navegação
- 🌈 **Visual neon cyberpunk** em alguns jogos
- 📱 **Design responsivo** e profissional

### 🤖 Tecnologia de Ponta
- 👁️ **Rastreamento facial e corporal** em tempo real
- ✋ **Detecção precisa de gestos** com MediaPipe
- 🎮 **Controles naturais** sem necessidade de hardware adicional
- ⚡ **Processamento otimizado** para performance fluida

### 🎮 Experiência do Jogador
- 📊 **Sistemas de pontuação** detalhados
- 🏆 **Níveis progressivos** de dificuldade
- 💫 **Efeitos visuais** impressionantes
- 🎯 **Feedback em tempo real** durante o jogo

---

## 🎯 Jogos Disponíveis

### 1. 🏓 **Pong Pro - Edição Premium**
**O clássico jogo Pong reinventado com visual neon cyberpunk!**

- 🎯 **Sistema de 5 níveis** (Iniciante → Lendário)
- 🎨 Visual neon moderno com efeitos especiais
- 🤖 IA progressiva que se adapta ao seu nível
- ✨ Efeitos de partículas em cada colisão
- ⏸️ Sistema de pausa e progressão completa

**Controle:** Movimento das mãos através da webcam

---

### 2. 🎯 **Acerte o Alvo**
**Um Whack-a-Mole moderno que testa seus reflexos!**

- ✋ Controle com **até 2 mãos simultâneas**
- 🔥 Sistema de **combo** para maximizar pontos
- 💎 Alvos com **valores diferentes**
- 💫 Efeitos visuais de **partículas** impressionantes
- ⏱️ Dificuldade progressiva - **60 segundos de ação pura**

**Controle:** Movimente as mãos para controlar os cursores na tela

---

### 3. 🚀 **Atirador Espacial**
**Space shooter épico controlado por gestos!**

- ✋ Controle de **mira com as mãos**
- 👊 **Atire fechando o punho** para ação intuitiva
- 👽 Alienígenas **animados** e desafiadores
- ❤️ Sistema de **vidas** estratégico
- 🌌 Efeitos visuais **espaciais** imersivos

**Controle:** Movimente as mãos para mirar e feche o punho para atirar

---

## 🚀 Instalação

### 📋 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- 🐍 **Python 3.8 ou superior**
- 📦 **pip** (gerenciador de pacotes Python)
- 📷 **Webcam** funcionando
- 💻 **Windows, macOS ou Linux**

### 📥 Passo a Passo

#### 1️⃣ **Clone o Repositório**

```bash
git clone https://github.com/seu-usuario/jogos-visao-computacional.git
cd jogos-visao-computacional
```

Ou baixe o ZIP e extraia em uma pasta.

#### 2️⃣ **Crie um Ambiente Virtual (Recomendado)**

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

#### 3️⃣ **Instale as Dependências**

```bash
pip install opencv-python mediapipe pygame streamlit numpy
```

Ou instale todas de uma vez:

```bash
pip install -r requirements.txt
```

> 💡 **Dica:** Se não tiver um arquivo `requirements.txt`, as dependências principais são:
> - `opencv-python>=4.8.0`
> - `mediapipe>=0.10.0`
> - `pygame>=2.5.0`
> - `streamlit>=1.28.0`
> - `numpy>=1.24.0`

#### 4️⃣ **Verifique a Instalação**

```bash
python -c "import cv2, mediapipe, pygame, streamlit; print('✅ Todas as dependências instaladas com sucesso!')"
```

---

## 💻 Como Usar

### 🎮 **Opção 1: Menu Interativo (Recomendado)**

1. **Inicie o menu Streamlit:**

```bash
streamlit run menu_jogos.py
```

2. **Acesse no navegador:**
   - O Streamlit abrirá automaticamente em `http://localhost:8501`
   - Ou acesse manualmente o endereço mostrado no terminal

3. **Selecione o jogo:**
   - Navegue pelo menu visual
   - Clique no botão **"🎮 Jogar"** do jogo desejado
   - O jogo abrirá em uma nova janela

4. **Jogue e divirta-se!**
   - Siga as instruções na tela
   - Feche o jogo para voltar ao menu

### 🎯 **Opção 2: Executar Jogos Individualmente**

```bash
# Pong Pro
python pong_pro.py

# Acerte o Alvo
python acerte_alvo.py

# Atirador Espacial
python atirador_espacial.py
```

---

## 🛠️ Tecnologias Utilizadas

### 🤖 **Visão Computacional e IA**

| Tecnologia | Versão | Uso |
|-----------|--------|-----|
| **OpenCV** | ≥4.8.0 | Processamento de imagens, captura de vídeo |
| **MediaPipe** | ≥0.10.0 | Detecção de mãos, poses e landmarks faciais |
| **NumPy** | ≥1.24.0 | Operações matemáticas e arrays |

### 🎮 **Desenvolvimento de Jogos**

| Tecnologia | Versão | Uso |
|-----------|--------|-----|
| **Pygame** | ≥2.5.0 | Engine gráfica, renderização, áudio |
| **Python** | ≥3.8 | Linguagem de programação principal |

### 🌐 **Interface Web**

| Tecnologia | Versão | Uso |
|-----------|--------|-----|
| **Streamlit** | ≥1.28.0 | Menu interativo e navegação |

---

## 📁 Estrutura do Projeto

```
jogos-visao-computacional/
│
├── 📄 menu_jogos.py              # Menu principal interativo (Streamlit)
├── 🏓 pong_pro.py                # Jogo Pong Pro
├── 🎯 acerte_alvo.py             # Jogo Acerte o Alvo
├── 🚀 atirador_espacial.py       # Jogo Atirador Espacial
├── 📄 requirements.txt           # Dependências do projeto
└── 📄 README.md                  # Documentação (este arquivo)
```

---

## ⚙️ Requisitos do Sistema

### 💻 **Hardware Mínimo**

- **Processador:** Dual-core 2.0 GHz ou superior
- **RAM:** 4 GB (8 GB recomendado)
- **Webcam:** Qualquer webcam USB compatível
- **Espaço em disco:** ~500 MB

### 🌐 **Software**

- **Sistema Operacional:** Windows 10+, macOS 10.14+, ou Linux (Ubuntu 18.04+)
- **Python:** 3.8 ou superior
- **Drivers:** Drivers atualizados da webcam

### 🌟 **Recomendações para Melhor Experiência**

- 💡 **Iluminação adequada:** Ambiente bem iluminado melhora a detecção
- 📷 **Webcam de qualidade:** Resolução mínima de 720p recomendada
- 🪑 **Espaço para movimento:** Alguns jogos exigem espaço para gestos
- 🚫 **Fundo neutro:** Evite fundos muito complexos ou movimentados

---

## ⚠️ Limitações e Considerações Importantes

### 🚫 **Não é Possível Fazer Deploy Online**

> **⚠️ ATENÇÃO:** Este projeto **NÃO pode ser feito deploy em plataformas web** (como Heroku, Vercel, Streamlit Cloud, etc.) devido às **limitações técnicas do Pygame**.

#### 🔴 **Por que não é possível fazer deploy?**

O **Pygame** é uma biblioteca de desenvolvimento de jogos que utiliza:

- 🖥️ **Superfície de desenho nativa do sistema operacional** (SDL)
- 🎮 **Janelas gráficas desktop** (Windows, macOS, Linux)
- 📱 **Acesso direto ao hardware gráfico** do computador
- 🖼️ **Sistema de eventos de janela** específico do SO

Essas características fazem com que o Pygame **funcione exclusivamente em ambientes desktop** e **não seja compatível com ambientes web ou servidores**.

#### 💻 **Onde o Projeto Funciona**

✅ **Funciona em:**
- 💻 Computadores desktop (Windows, macOS, Linux)
- 🖥️ Ambiente local com Python instalado
- 📦 Máquinas virtuais com interface gráfica
- 🖱️ Servidores com display (X11, VNC, etc.)

❌ **NÃO funciona em:**
- 🌐 Plataformas de deploy web (Streamlit Cloud, Heroku, Vercel)
- 📱 Navegadores web (browsers)
- ☁️ Servidores sem interface gráfica
- 📲 Dispositivos móveis (Android/iOS)

#### 🎯 **Alternativas para Web**

Se você precisar fazer deploy web, considere:

- 🔄 **Reescrever os jogos** usando bibliotecas web-compatíveis (Three.js, Phaser.js)
- 🌐 **Utilizar WebRTC** para streaming de vídeo e processamento no cliente
- ⚡ **Converter para WebAssembly** (complexo e limitado)

#### ✅ **Como Executar Localmente**

Para usar este projeto, você **deve executá-lo localmente**:

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/jogos-visao-computacional.git

# Instale as dependências
pip install -r requirements.txt

# Execute o menu (localmente)
streamlit run menu_jogos.py
```

> 💡 **Nota:** O menu Streamlit funciona localmente, mas os jogos Pygame abrem em janelas desktop separadas.

---

## 🎮 Detalhes dos Jogos

### 🏓 **Pong Pro - Manual do Jogador**

#### 🎯 Objetivo
Ganhe pontos rebatendo a bola para a área do oponente. Vença todos os 5 níveis para se tornar um **Lendário**!

#### 🎮 Controles
- **Movimento da mão:** A raquete segue o movimento da sua mão verticalmente
- **Pause:** Pressione `P` ou `ESC` para pausar
- **Sair:** Pressione `ESC` duas vezes ou feche a janela

#### 📊 Níveis de Dificuldade

| Nível | Nome | Velocidade | IA |
|-------|------|------------|----|
| 1 | Iniciante | ⭐ | Básica |
| 2 | Intermediário | ⭐⭐ | Moderada |
| 3 | Avançado | ⭐⭐⭐ | Agressiva |
| 4 | Expert | ⭐⭐⭐⭐ | Muito Agressiva |
| 5 | Lendário | ⭐⭐⭐⭐⭐ | Máxima |

---

### 🎯 **Acerte o Alvo - Manual do Jogador**

#### 🎯 Objetivo
Acertar o máximo de alvos possível em **60 segundos** para alcançar a maior pontuação!

#### 🎮 Controles
- **Mão esquerda:** Controla o cursor esquerdo na tela
- **Mão direita:** Controla o cursor direito na tela
- **Acertar alvo:** Posicione o cursor sobre o alvo para pontuar

#### 💰 Sistema de Pontos
- **Alvo Azul:** 10 pontos
- **Alvo Verde:** 20 pontos
- **Alvo Amarelo:** 30 pontos
- **Alvo Vermelho:** 50 pontos
- **Combo:** Pontuação multiplicada ao acertar vários alvos rapidamente

#### 🏆 Dicas Pro
- ✋ Use **ambas as mãos** simultaneamente para maximizar pontos
- 🔥 Mantenha **combos** para multiplicar sua pontuação
- 👀 Priorize **alvos vermelhos** para mais pontos

---

### 🚀 **Atirador Espacial - Manual do Jogador**

#### 🎯 Objetivo
Sobreviva o maior tempo possível destruindo alienígenas invasores!

#### 🎮 Controles
- **Mover mira:** Movimente sua mão para posicionar a mira
- **Atirar:** Feche o punho para disparar
- **Pause:** Pressione `P` ou `ESC`

#### ❤️ Sistema de Vidas
- Você começa com **3 vidas**
- Perde uma vida quando um alienígena te alcança
- Game Over quando todas as vidas são perdidas

#### 👽 Tipos de Alienígenas

| Cor | Velocidade | Pontos |
|-----|------------|--------|
| 🔴 Vermelho | Lenta | 10 |
| 🟠 Laranja | Média | 20 |
| 🟣 Roxo | Rápida | 30 |
| 🟢 Verde | Muito Rápida | 50 |

#### 💎 Power-ups
Mantenha-se atento aos power-ups especiais que podem aparecer!

---

## 🎨 Interface do Usuário (UI/UX)

### 🎯 **Design Philosophy**

Este projeto foi desenvolvido com foco em **usabilidade**, **acessibilidade** e **experiência visual**:

#### ✨ **Princípios de Design**

1. **🎨 Visual Moderno**
   - Cores vibrantes e gradientes suaves
   - Efeitos neon cyberpunk em jogos selecionados
   - Animações fluidas e responsivas

2. **👥 User-Friendly**
   - Controles intuitivos baseados em gestos naturais
   - Feedback visual imediato
   - Instruções claras em cada jogo

3. **♿ Acessibilidade**
   - Interface simples e direta
   - Compatível com diferentes tipos de iluminação
   - Ajustes automáticos de sensibilidade

4. **📱 Responsividade**
   - Menu centralizado e organizado
   - Navegação intuitiva
   - Informações bem estruturadas

### 🎨 **Paleta de Cores**

Os jogos utilizam paletas cuidadosamente selecionadas:

- **Pong Pro:** Neon Cyberpunk (Pink, Cyan, Purple)
- **Acerte o Alvo:** Modern Gradient (Purple, Pink, Cyan)
- **Atirador Espacial:** Space Theme (Dark Blue, Yellow, Red)

---

## 🐛 Solução de Problemas

### ❌ **Problemas Comuns**

#### 🔴 **Webcam não detectada**

```bash
# Verifique se a webcam está conectada
# Teste com outro aplicativo primeiro

# No Windows, verifique no Gerenciador de Dispositivos
```

**Solução:**
- Verifique os drivers da webcam
- Feche outros aplicativos que podem estar usando a câmera
- Tente desligar e ligar a webcam novamente

---

#### 🔴 **Erro ao importar bibliotecas**

```bash
# Instale as dependências novamente
pip install --upgrade opencv-python mediapipe pygame streamlit numpy
```

---

#### 🔴 **Jogo muito lento ou travando**

**Soluções:**
- Feche outros aplicativos pesados
- Reduza a resolução da webcam (se disponível nas configurações)
- Verifique se há processos Python em execução em segundo plano

---

#### 🔴 **Detecção de gestos não funciona bem**

**Soluções:**
- 💡 Melhore a **iluminação** do ambiente
- 🚫 Use um **fundo neutro** e estático
- 📏 Mantenha-se a uma **distância adequada** da câmera (1-2 metros)
- 👕 Use roupas com **contraste** com o fundo

---

## 🤝 Contribuindo

Contribuições são sempre bem-vindas! Sinta-se à vontade para:

- 🐛 **Reportar bugs**
- 💡 **Sugerir novos jogos**
- ⭐ **Fazer fork e melhorar o projeto**
- 📖 **Melhorar a documentação**

### 📝 **Como Contribuir**

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingGame`)
3. Commit suas mudanças (`git commit -m 'Adiciona novo jogo incrível'`)
4. Push para a branch (`git push origin feature/AmazingGame`)
5. Abra um Pull Request

---

## 📈 Roadmap Futuro

- [ ] 🎮 Novos jogos adicionados
- [ ] 🎨 Temas personalizáveis
- [ ] 📊 Sistema de ranking online
- [ ] 🔧 Configurações avançadas de calibração
- [ ] 📱 Suporte para dispositivos móveis
- [ ] 🌍 Tradução para múltiplos idiomas
- [ ] 🎵 Trilhas sonoras personalizadas

---

## 📚 Recursos de Aprendizado

### 📖 **Documentação Oficial**

- [OpenCV Documentation](https://docs.opencv.org/)
- [MediaPipe Solutions](https://google.github.io/mediapipe/solutions/)
- [Pygame Documentation](https://www.pygame.org/docs/)
- [Streamlit Documentation](https://docs.streamlit.io/)

### 🎓 **Tutoriais Recomendados**

- Visão Computacional com Python
- Detecção de Gestos com MediaPipe
- Desenvolvimento de Jogos com Pygame

---

## 👥 Autores

**Desenvolvedor Principal**
- GitHub: [@seu-usuario](https://github.com/seu-usuario)

---

## 📝 Licença

Este projeto está sob a licença **MIT**. Veja o arquivo `LICENSE` para mais detalhes.

```
MIT License

Copyright (c) 2024 [Seu Nome]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 🙏 Agradecimentos

- 🎨 **MediaPipe Team** - Pela incrível biblioteca de detecção
- 🐍 **Pygame Community** - Pelo engine de jogos poderoso
- 👥 **OpenCV Contributors** - Pela ferramenta essencial de visão computacional
- 🌟 **Todos os usuários** que testam e sugerem melhorias!

---

## ⭐ **Gostou do Projeto?**

Se este projeto foi útil para você, considere dar uma ⭐ no repositório!

---

<div align="center">

**🎮 Divirta-se jogando! 🎮**

Made with ❤️ and ☕

![Visitor Count](https://visitor-badge.laobi.icu/badge?page_id=seu-usuario.jogos-visao-computacional)

</div>

---

## 📞 Contato e Suporte

- 📧 **Email:** seu-email@exemplo.com
- 💬 **Issues:** [GitHub Issues](https://github.com/seu-usuario/jogos-visao-computacional/issues)
- 🐦 **Twitter:** [@seu-twitter](https://twitter.com/seu-twitter)

---

<div align="center">

**⭐ Se você achou este projeto interessante, considere dar uma estrela! ⭐**

</div>

