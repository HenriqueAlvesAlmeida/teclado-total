<div align="center">

# ⌨️ Teclado Total

*Testa cada tecla do teclado, diagnostica e repara falhas no Windows, testa os LEDs e ainda ensina digitação.*

<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#"/>
<img src="https://img.shields.io/badge/plataforma-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white" alt="plataforma"/>
<img src="https://img.shields.io/badge/vers%C3%A3o-1.4-2ea44f?style=flat-square" alt="versão"/>
<img src="https://img.shields.io/badge/status-Funcional-f59e0b?style=flat-square" alt="status"/>
<img src="https://img.shields.io/badge/c%C3%B3digo-fechado-6b7280?style=flat-square" alt="código"/>
<img src="https://img.shields.io/badge/feito%20com-IA%20%C2%B7%20Claude-D97757?style=flat-square&logo=claude&logoColor=white" alt="feito com"/>

[*⬇️ Baixar a versão mais recente*](https://github.com/HenriqueAlvesAlmeida/teclado-total/releases/latest)

</div>

<p align="center"><img src="docs/captura-teste.png" alt="Teclado Total" width="820"/></p>

## 💡 Por que este projeto existe

Teclado com tecla falhando é um dos problemas mais comuns que chegam para um técnico, e quase nunca dá para saber de cara se é defeito físico, sujeira, driver ou uma configuração escondida do Windows (como a Filtragem de teclas). Os testadores online não pegam teclas como Win, PrtSc e AltGr e não ajudam a consertar. Eu quis uma ferramenta que testasse tudo, apontasse a causa e já aplicasse a correção.

## 🎯 Objetivo

Descobrir em poucos minutos se o teclado tem defeito de verdade, corrigir o que é configuração ou driver e entregar um laudo para o cliente.

## ✨ O que ele faz

- Testa todas as teclas, inclusive Win, PrtSc, Menu, AltGr, Shift/Ctrl/Alt da esquerda e da direita, Enter numérico e teclas de mídia
- Layouts ABNT2 e EUA, teste guiado, repique (tecla dupla), tecla presa e anti-ghosting
- Identifica o modelo do teclado (fabricante, VID/PID) e guarda um perfil por modelo
- *Diagnóstico e reparo em 5 passos*: Filtragem/Aderência, repetição, layout, driver, reinstalação do dispositivo e limpeza guiada
- Teste de LEDs: Caps/Num/Scroll Lock, RGB pela Iluminação dinâmica do Windows 11 e teste guiado
- Curso de digitação com 24 lições, teste de velocidade e jogo
- Laudo HTML com mapa do teclado, problemas encontrados e recomendações

## 📸 Capturas de tela

<p align="center">
  <img src="docs/captura-reparo.png" width="400"/>
  <img src="docs/captura-leds.png" width="400"/>
  <img src="docs/captura-digitacao.png" width="400"/>
</p>

## 🛠️ Feito com

<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#"/> <img src="https://img.shields.io/badge/.NET%20Framework%204.8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET Framework 4.8"/> <img src="https://img.shields.io/badge/WinForms-0078D4?style=flat-square&logo=windows&logoColor=white" alt="WinForms"/> <img src="https://img.shields.io/badge/Raw%20Input-444?style=flat-square" alt="Raw Input"/> <img src="https://img.shields.io/badge/Windows%20API-444?style=flat-square" alt="Windows API"/>

## 🚀 Como usar

1. Baixe o `TecladoTotal-v1.4.exe` na aba *Releases* (não precisa instalar nem ser administrador)
2. Na aba *Testar teclado*, escolha o layout e aperte todas as teclas, ou use o *teste guiado*
3. Clique numa tecla na tela para marcar OK, defeito ou "não existe"
4. Achou problema? Abra *Diagnóstico e reparo* e siga os 5 passos
5. Clique em *Gerar laudo* para salvar o resultado

## ⌨️ Comandos

| Comando | O que faz |
|---|---|
| `TecladoTotal-v1.4.exe` | Abre o programa |
| `TecladoTotal-v1.4.exe /demo` | Modo demonstração |
| `TecladoTotal-v1.4.exe /reparo` | Abre direto no diagnóstico e reparo |
| `TecladoTotal-v1.4.exe /treino` | Abre direto no curso de digitação |
| `TecladoTotal-v1.4.exe /leds` | Abre direto no teste de LEDs |

## 📋 Requisitos

- Windows 10 ou 11
- .NET Framework 4.8 (já vem no Windows)
- Administrador só para reiniciar ou reinstalar o driver

## 🔒 Segurança e limites

- Os atalhos de acessibilidade ficam desligados só enquanto o app está aberto e voltam ao fechar
- Recolocar o layout ABNT2 remove os outros layouts do português (o app avisa antes)
- O RGB proprietário de algumas marcas não aceita comandos externos: nesses casos o teste de LEDs é guiado

## 🤖 Como foi feito

Este projeto foi criado com *Vibe Coding*: eu defini o problema, descrevi o comportamento esperado, testei e revisei cada versão, e o código foi escrito em parceria com o *Claude*, a IA da Anthropic. As decisões, os testes e a responsabilidade pelo projeto são minhas.

Achou um problema ou tem uma ideia? Abra uma [issue](https://github.com/HenriqueAlvesAlmeida/teclado-total/issues). 🙌

## 🗺️ Histórico e próximos passos

- [x] v1.0 a v1.2: teste completo, curso de digitação e proteção contra atalhos
- [x] v1.3: identificação do modelo e diagnóstico em 5 passos
- [x] v1.4: gancho de teclado em thread própria com vigia
- [ ] Confirmar a v1.4 em vários teclados reais
- [ ] RGB proprietário via OpenRGB

## 📄 Licença

Projeto de código fechado: este repositório mostra o que o programa faz e como usar, e o programa pronto fica na aba Releases. Veja [LICENSE](LICENSE).

---
<p align="center"><sub>Feito por <a href="https://github.com/HenriqueAlvesAlmeida">@HenriqueAlvesAlmeida</a> com Vibe Coding + Claude</sub></p>
