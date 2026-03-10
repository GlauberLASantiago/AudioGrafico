# 🌌 Visualizador de Áudio Psicodélico

O **Visualizador de Áudio Psicodélico** é uma aplicação web interativa que transforma o áudio captado pelo microfone em experiências visuais dinâmicas e imersivas em tempo real. Com diferentes estilos gráficos, efeitos responsivos ao som e troca automática de visual durante pausas de silêncio, o projeto combina arte generativa, análise de áudio e interação visual em uma interface envolvente.

## ✨ Funcionalidades

- Captura de áudio em tempo real pelo microfone
- Visualização responsiva baseada em frequência e forma de onda
- Múltiplos estilos visuais interativos:
  - Mandala Cósmica
  - Onda de Frequência
  - Explosão de Partículas
  - Círculo de Barras
  - Túnel Neon
  - Matriz Digital
  - Flor de Lótus
  - Caos Elétrico
- Alternância automática de estilo após períodos de silêncio
- Exibição opcional de gráfico inferior:
  - espectro em barras
  - onda sonora em linha
  - sem gráfico
- Controle de sensibilidade da resposta visual
- Controle de velocidade do ciclo de cores
- Interface que desaparece automaticamente para foco total na visualização
- Suporte a modo tela cheia

## 🛠️ Tecnologias Utilizadas

- **HTML5**
- **CSS3**
- **JavaScript**
- **Tailwind CSS**
- **Canvas API**
- **Web Audio API**

## 🎧 Como funciona

A aplicação solicita acesso ao microfone do dispositivo e utiliza os dados de áudio captados para alimentar um analisador em tempo real. Com base nesses sinais, diferentes renderizações gráficas são desenhadas no canvas, reagindo à intensidade, frequência e dinâmica sonora.

Além disso, quando a opção de troca automática está ativada, o sistema detecta momentos de silêncio e alterna o estilo visual automaticamente, criando uma experiência mais variada e fluida.

## ▶️ Como usar

1. Abra o projeto em um navegador moderno.
2. Permita o acesso ao microfone.
3. Clique em **Iniciar Gravação**.
4. Fale, cante ou reproduza sons próximos ao microfone.
5. Ajuste os controles visuais conforme desejar:
   - estilo visual
   - gráfico inferior
   - sensibilidade
   - velocidade das cores
6. Mova o mouse para exibir novamente os controles.
7. Use o botão **Tela Cheia** para uma experiência mais imersiva.

## 🎨 Modos Visuais

O projeto oferece diferentes interpretações gráficas do som, cada uma com comportamento próprio:

- **Mandala Cósmica**: formas radiais com aparência orgânica
- **Onda de Frequência**: estrutura circular fluida baseada no espectro
- **Explosão de Partículas**: efeitos de pulsação e partículas em batidas
- **Círculo de Barras**: barras circulares reativas
- **Túnel Neon**: camadas geométricas em profundidade
- **Matriz Digital**: blocos visuais inspirados em painéis eletrônicos
- **Flor de Lótus**: pétalas que se expandem conforme a energia sonora
- **Caos Elétrico**: traços instáveis e intensos para sons mais fortes

## ⚙️ Controles Disponíveis

- **Troca no Silêncio**: alterna automaticamente o estilo visual após um intervalo sem som
- **Estilo Visual**: define o renderizador principal
- **Gráfico Inferior**: adiciona uma camada complementar de análise visual
- **Sensibilidade**: ajusta a intensidade da resposta gráfica ao áudio
- **Ciclo de Cores**: controla a velocidade da transição cromática
- **Tela Cheia**: expande a experiência para o monitor inteiro

## 🌐 Compatibilidade

Recomenda-se o uso em navegadores modernos com suporte a:

- **Web Audio API**
- **Canvas API**
- **getUserMedia**

Exemplos:
- Google Chrome
- Microsoft Edge
- Opera

## ⚠️ Permissões

Para funcionar corretamente, o projeto precisa de permissão para acessar o **microfone** do dispositivo. Sem essa autorização, a visualização não poderá ser iniciada.

## 📁 Estrutura do Projeto

Como o projeto está concentrado em um único arquivo HTML, sua estrutura é simples:

- **HTML**: organização da interface
- **CSS**: identidade visual, animações e comportamento dos elementos
- **JavaScript**: captura de áudio, análise sonora, renderização gráfica e interações

## 📄 Licença

Este projeto pode ser utilizado para fins educacionais, artísticos e experimentais.
