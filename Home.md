# Bem-vindo a Clarity wiki!

## Descrição
O Projeto de Detecção e Substituição de Ambiguidades em Textos é uma iniciativa inovadora no campo da inteligência artificial, desenvolvida com o foco em auxiliar pessoas com dificuldades cognitivas na interpretação de textos ambiguos. Essas dificuldades podem resultar em mal-entendidos, falta de clareza e barreiras na comunicação para esse grupo de indivíduos.

## Principais recursos planejados
 - Detecção de ambiguidade
 - Substituição do texto por um mais acessivel
 - Interface simples e intuitiva

## Fases

**Análise de Requisitos**: Nesta fase inicial, foi realizada uma análise detalhada dos requisitos do projeto, levando em consideração as diferentes opções de implementação discutidas, como uma extensão no navegador ou um site de leitura de texto. As necessidades específicas das pessoas com dificuldades cognitivas foram identificadas e consideradas para determinar a abordagem mais adequada.

**Definição da Arquitetura:** Com base na análise de requisitos, a arquitetura da solução foi definida. Decidiu-se criar uma extensão para navegadores que fosse capaz de ler uma parte selecionada do texto em uma página. Além disso, um site foi planejado para aceitar texto escrito e fornecer a funcionalidade de detecção e substituição de ambiguidades.

**Pesquisa de IA existente:** Para otimizar o desenvolvimento, foram realizadas pesquisas sobre soluções de inteligência artificial prontas que já abordassem a detecção e eliminação de ambiguidades em textos. Avaliou-se a viabilidade de utilizar essas IAs existentes e adaptá-las às necessidades específicas do projeto.

**Desenvolvimento da Ferramenta:** Com base na pesquisa realizada, deu-se início ao desenvolvimento da extensão para navegadores e do site. As funcionalidades de detecção de ambiguidades e geração de substituições claras e não ambíguas foram implementadas. A extensão foi projetada para ler uma parte selecionada do texto em uma página, enquanto o site foi desenvolvido para aceitar texto escrito e fornecer resultados imediatos.

## Tecnologias escolhidas
Para o desenvolvimento da extensão, optamos por utilizar as seguintes tecnologias:

- **HTML, CSS e JavaScript:** Essa stack permite que a extensão seja desenvolvida de forma nativa, seguindo as diretrizes e padrões do Chrome.

- **React:** A escolha do React proporciona uma experiência de desenvolvimento eficiente e flexível para o site.

- **Soffos IA:** Para a parte de detecção e eliminação de ambiguidades em textos, decidimos utilizar a IA Soffos. A Soffos é uma IA desenvolvida especificamente para processamento de linguagem natural e possui capacidades avançadas de análise e compreensão textual. Sua utilização nos permite aproveitar uma solução de IA já existente, otimizando o tempo e recursos necessários para desenvolver uma tecnologia semelhante do zero. A Soffos será integrada à nossa ferramenta para detectar ambiguidades e gerar substituições claras e não ambíguas.

- **ChatGPT:** Também utilizado para detectação e eliminação de ambiguidade. O ChatGPT disponibilza respostas de forma mais rápida que a Soffos IA, porém sem tanta exatidão, além de ter mais cuidado com a mensagem enviada para receber a resposta desejada.

## Prototype
- [Figma](https://www.figma.com/file/kK4ddNcX3mln0w9z4PNOWK/Untitled?type=design&node-id=0-1)

## Metodologia Utilizada: XP
#### Práticas:
* Pair Programming
* Sit Together
* Energized Work

## User Stories

Como um usuário da extensão de detecção e substituição de ambiguidades:
  - [x] Eu gostaria de poder selecionar um trecho de texto em uma página no Chrome e receber substituições claras e não ambíguas para as expressões ambíguas presentes nesse trecho selecionado.

  - [x] Eu gostaria que a extensão fosse fácil de usar, com uma interface intuitiva que me permita ativar e desativar facilmente a funcionalidade de detecção e substituição de ambiguidades.

  - [x] Eu gostaria que a extensão funcionasse de forma eficiente e responsiva, oferecendo substituições em tempo real, sem afetar negativamente o desempenho do navegador.

Como um usuário do site de detecção e substituição de ambiguidades:

  - [x] Eu gostaria de poder inserir um texto escrito no site e receber substituições claras e não ambíguas para as expressões ambíguas presentes nesse texto.

  - [x] Eu gostaria de ver o resultado das substituições de forma clara e organizada, para que eu possa entender facilmente as mudanças feitas no texto original.

  - [x] Eu gostaria de poder copiar o texto substituído do site para utilizá-lo em outros contextos ou plataformas.

  - [x] Eu gostaria de ter acesso a informações adicionais sobre ambiguidades em textos, incluindo dicas e orientações para melhorar minha compreensão e comunicação escrita.

  - [x] Eu gostaria de poder facilmente ter acesso a informações sobre como o site funciona. Isso me forneceria uma visão geral do processo de detecção e substituição de ambiguidades, além de instruções claras sobre como utilizar a ferramenta de maneira eficiente.

  - [x] Eu gostaria de ter a opção de visualizar as respostas de diferentes inteligências artificiais, a fim de tomar a melhor decisão ao reformular o texto.

## Estrutua Final da aplicação

<img src="https://github.com/Hackatona-AGES-2023/Clarity/assets/105082814/bc507b7a-b0a1-4fb1-b141-7cd2a74441d7" width="450">

## Routes
```
post('/exec')
body: {
     message: string,
     isGpt: boolean
}
```

## Como utilizar cada parte do projeto
- [Frontend](https://github.com/Hackatona-AGES-2023/Clarity/tree/main/frontend)
- [Extensão](https://github.com/Hackatona-AGES-2023/Clarity/tree/main/extension)
- [Backend](https://github.com/Hackatona-AGES-2023/Clarity/tree/main/backend)

