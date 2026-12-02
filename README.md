

# 📡 Aprendendo o Protocolo TCP/IP

Página educacional em HTML, CSS e JavaScript desenvolvida durante o **estágio de Desenvolvimento de Sistemas no SENAI Afonso Greco (Nova Lima/MG)**, com o intuito de auxiliar estudantes na compreensão do protocolo TCP/IP de forma visual, interativa e acessível.

![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-brightgreen)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

🔗 **Acesse a página:** [https://pedrohms11.github.io/TCP-IP/](https://pedrohms11.github.io/TCP-IP/)

---

## 📖 Sobre

Página educacional sobre o modelo TCP/IP: quatro camadas, handshake de três vias (SYN, SYN-ACK, ACK), endereçamento IP e MAC, e os protocolos TCP e UDP com seus riscos de segurança. Material de apoio para estudantes iniciantes em redes e cibersegurança.

## ✨ Recursos

- **Design responsivo** com tema escuro tecnológico (tons de azul e ciano)
- **Cards interativos** (accordion nativo com `<details>`) para as camadas, handshake, TCP/UDP, aplicação, riscos e enlace
- **Stepper de navegação passo a passo** na Camada de Rede, com barra de progresso, bolinhas clicáveis e navegação por teclado (← →)
- **Balão "Saiba mais"** (popover acessível) na seção de topologia, com fechamento por `Esc` e clique fora
- **Diagrama ilustrativo** do handshake TCP
- **Topologia de rede interativa** incorporada via iframe (Shumoku)
- **Simulação interativa** de tráfego TCP/IP (NetLab v5)
- **Abordagem introdutória** sobre riscos de segurança em TCP e UDP

## 🛠️ Tecnologias

- **HTML5** — estrutura semântica, `<details>` nativo e iframes com `loading="lazy"`
- **CSS3** — gradientes, variáveis, grid, animações e layout responsivo
- **JavaScript vanilla** — stepper e popover, sem dependências externas
- **Acessibilidade** — ARIA (`role="dialog"`, `aria-expanded`, `aria-controls`), navegação por teclado e foco gerenciado

## 🚀 Como usar

1. Acesse diretamente a página publicada: [https://pedrohms11.github.io/TCP-IP/](https://pedrohms11.github.io/TCP-IP/)
2. Ou clone o repositório e abra localmente:
   ```bash
   git clone https://github.com/pedrohms11/TCP-IP.git
   ```
3. Certifique-se de que `topologia.html` e `netlab_v5.1.html` estão no mesmo diretório do `index.html`
4. Abra o `index.html` em qualquer navegador moderno

> **Observação:** a topologia e a simulação são carregadas via `<iframe loading="lazy">`, ou seja, só são baixadas quando o usuário rola até elas. Caso os arquivos auxiliares não estejam presentes, essas seções ficarão em branco.

## 📂 Estrutura do projeto

```
TCP-IP/
├── index.html          # Página principal (cards, stepper, popover)
├── topologia.html      # Topologia interativa (Shumoku)
├── netlab_v5.1.html    # Simulação de tráfego TCP/IP (NetLab)
└── README.md
```

## 🎯 Público-alvo

Estudantes de redes de computadores, cibersegurança e iniciantes que desejam compreender o funcionamento do protocolo TCP/IP de forma prática, visual e interativa.

## 🏫 Contexto de desenvolvimento

Projeto desenvolvido durante o estágio no curso de **Desenvolvimento de Sistemas** do **SENAI Afonso Greco — Nova Lima/MG**, sob orientação docente, como material de apoio ao aprendizado de redes de computadores. 
## 🤝 Contribuições

Sugestões, correções e melhorias são bem-vindas. Sinta-se à vontade para abrir uma *issue* ou enviar um *pull request*.

## 📄 Licença

Projeto educacional de uso livre para fins de aprendizado.


