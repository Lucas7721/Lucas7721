# Lucas Soares

**Desenvolvedor back-end Python · automação, coleta de dados e processamento de mídia**

<p>
  <a href="https://www.linkedin.com/in/lucas-soares-77054b30b/">
    <img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/Lucas7721?tab=repositories">
    <img alt="Repositórios" src="https://img.shields.io/badge/Repositórios-111111?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

## Sobre mim

Sou desenvolvedor back-end com foco em Python e estudante de Ciência da Computação. Trabalho principalmente com captura de dados por HTTP, integração com APIs, web scraping e processamento de vídeo.

Boa parte da minha experiência é com sistemas que dependem de serviços externos, nos quais sessões expiram, respostas mudam e conexões caem. Por isso, dou bastante atenção ao tratamento de falhas, aos logs e aos testes.

Também participo de projetos full stack em TypeScript, da API à interface, e desenvolvo aplicativos desktop e Android quando o projeto pede.

## Experiência

### Captura HTTP e integração com APIs

- Integração direta com APIs, incluindo autenticação, cookies e renovação de sessões.
- Substituição de fluxos que dependiam de navegador por requisições HTTP.
- Captura e download de streams HLS e DASH, ao vivo e sob demanda.

### Web scraping e automação

- Coleta de dados com requisições HTTP, Playwright e Selenium.
- Paginação, limites de coleta, remoção de duplicados e exportação de dados estruturados.
- Ferramentas de linha de comando para automatizar tarefas manuais.

### Investigação técnica e formatos de mídia

- Análise de tráfego HTTP para entender APIs com pouca ou nenhuma documentação.
- Conhecimento da estrutura interna de vídeos em streaming, como manifestos, segmentos, faixas e MP4 fragmentado.
- Noções práticas de criptografia, tokens e certificados aplicadas à integração de sistemas.
- Persistência para investigar problemas difíceis até a causa e documentar o que foi descoberto.

### Confiabilidade

- Tratamento explícito de falhas, com o motivo de cada erro registrado.
- Retomada de processos sem refazer o que já foi concluído.
- Controle de execuções simultâneas para evitar conflitos entre processos.

### Arquitetura, código limpo e testes

- Projetos organizados com DDD e arquitetura hexagonal.
- Refatoração de código legado, com remoção de duplicações e de fluxos sem uso.
- Testes automatizados com Pytest, tipagem com mypy e padronização com Ruff.

### Dados e armazenamento

- Projetos integrados com PostgreSQL para controlar tarefas, estados e resultados.
- Envio e recuperação de arquivos no AWS S3.

### Ambientes, redes e acesso remoto

- Configuração de computadores Windows para acesso remoto, com SSH, VPN e área de trabalho remota.
- Scripts em PowerShell para atualizar várias máquinas, coletar logs e diagnosticar problemas de rede.
- Uso do Android Studio, do emulador Android e de máquinas virtuais quando o projeto exige um ambiente específico.

## Projetos públicos

### [Kwai Collector](https://github.com/Lucas7721/VoxRadar_technical_challenges/tree/solution/kwai-nivel1-lucas7721-ddd)

Ferramenta de linha de comando que coleta posts e comentários públicos do Kwai e exporta os dados em JSON. Foi a minha solução para um desafio técnico.

- Busca por palavra-chave, por perfil ou pelos comentários de uma postagem.
- Coleta por HTTP, sem login e sem navegador.
- Código organizado com DDD e Ports & Adapters.

`Python` `HTTPX` `Pydantic` `Typer` `Pytest`

### [App Metric](https://github.com/Lucas7721/App-metric)

Aplicativo desktop que rastreia um objeto em um vídeo e analisa o movimento dele.

- Rastreamento com os algoritmos CSRT e KCF do OpenCV.
- Cálculo de velocidade, distância percorrida e eficiência da trajetória.
- Exportação do vídeo processado, da trajetória em CSV e de um relatório em texto.

`Python` `OpenCV` `CustomTkinter`

### [MedAlert24](https://github.com/Lucas7721/App-MedAlert24)

Aplicação full stack para controlar medicamentos de várias pessoas na mesma conta.

- Perfis separados, cada um com agenda diária, medicamentos e histórico de doses.
- Autenticação com JWT e validação de dados com Zod.
- Monorepo com tipos e regras compartilhados entre a API e a interface.

`TypeScript` `React` `Express` `SQLite` `Tailwind CSS`

## Projetos privados e colaborações

### AI Race Tycoon

Jogo de simulação e gestão, em desenvolvimento na Godot, no qual o jogador administra um laboratório de inteligência artificial.

- Contratação de funcionários, contratos, pesquisa, infraestrutura e lançamento de modelos de IA.
- Economia própria, com laboratórios rivais, mercado dinâmico, eventos e condições de vitória.
- Código dividido por funcionalidade, com regras do jogo separadas das telas e sistema de salvamento.

`Godot` `GDScript`

### Plataforma de acompanhamento estético

Projeto em equipe para acompanhar pacientes antes e depois de procedimentos.

- Desenvolvi a API, com sessões, permissões, agenda e auditoria.
- Integrei o front-end ao servidor, substituindo os dados salvos no navegador.
- Criei o envio de mensagens e de retornos da profissional aos pacientes.
- Empacotei o sistema como aplicativo instalável para Windows.

`TypeScript` `Fastify` `SQLite` `React` `Electron`

### App Android para tradução de mangás

Projeto em equipe que envia capítulos baixados no celular para um servidor de tradução e os substitui pela versão traduzida.

- Fila persistente, que retoma traduções já enviadas.
- Upload e download em streaming, sem carregar o arquivo inteiro na memória.
- Validação e backup antes de substituir o capítulo original.

`TypeScript` `React` `Capacitor` `Java`

## Ferramentas para o dia a dia

Quando uma tarefa fica repetitiva, costumo criar uma ferramenta para resolvê-la. Algumas são de uso privado:

- **Extensões para Chrome e Edge:** criadas por mim para agilizar tarefas repetitivas no navegador.
- **Transcrição local:** converte lotes de áudios e vídeos em texto com Whisper, usando GPU ou CPU, sem enviar os arquivos para serviços externos.

`JavaScript` `Manifest V3` `Python` `Whisper` `PowerShell`

## Tecnologias

**Back-end e dados**

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111111" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white" />
  <img alt="AWS S3" src="https://img.shields.io/badge/AWS_S3-569A31?style=flat-square" />
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
  <img alt="Fastify" src="https://img.shields.io/badge/Fastify-111111?style=flat-square&logo=fastify&logoColor=white" />
  <img alt="Express" src="https://img.shields.io/badge/Express-111111?style=flat-square&logo=express&logoColor=white" />
  <img alt="Pydantic" src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" />
  <img alt="HTTPX" src="https://img.shields.io/badge/HTTPX-1F6FEB?style=flat-square" />
  <img alt="curl_cffi" src="https://img.shields.io/badge/curl__cffi-073551?style=flat-square&logo=curl&logoColor=white" />
  <img alt="Pandas" src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
</p>

**Automação, vídeo e IA**

<p>
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" />
  <img alt="Selenium" src="https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white" />
  <img alt="FFmpeg" src="https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white" />
  <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img alt="YOLO" src="https://img.shields.io/badge/YOLO-111111?style=flat-square" />
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img alt="Torchaudio" src="https://img.shields.io/badge/Torchaudio-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img alt="Whisper" src="https://img.shields.io/badge/Whisper-412991?style=flat-square" />
</p>

**Interfaces e ferramentas**

<p>
  <img alt="React" src="https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white" />
  <img alt="Electron" src="https://img.shields.io/badge/Electron-1F1F1F?style=flat-square&logo=electron&logoColor=9FEAF9" />
  <img alt="Godot" src="https://img.shields.io/badge/Godot-478CBF?style=flat-square&logo=godotengine&logoColor=white" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
  <img alt="Pytest" src="https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
  <img alt="Poetry" src="https://img.shields.io/badge/Poetry-60A5FA?style=flat-square&logo=poetry&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img alt="PowerShell" src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square" />
  <img alt="Android Studio" src="https://img.shields.io/badge/Android_Studio-3DDC84?style=flat-square&logo=androidstudio&logoColor=white" />
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>

## Atividade no GitHub

<p align="center">
  <img
    alt="Estatísticas do GitHub"
    height="190"
    src="https://my-status-lucas-projects-383d7e29.vercel.app/api?username=Lucas7721&show_icons=true&count_private=true&include_all_commits=true&theme=dark&locale=pt-br"
  />
  <img
    alt="Linguagens mais usadas"
    height="190"
    src="https://my-status-lucas-projects-383d7e29.vercel.app/api/top-langs/?username=Lucas7721&theme=dark&layout=compact&custom_title=Linguagens&langs_count=6&exclude_repo=App-Scan-AI"
  />
</p>

<p align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="https://raw.githubusercontent.com/Lucas7721/Lucas7721/output/pacman-contribution-graph-dark.svg"
    />
    <source
      media="(prefers-color-scheme: light)"
      srcset="https://raw.githubusercontent.com/Lucas7721/Lucas7721/output/pacman-contribution-graph.svg"
    />
    <img
      alt="Animação do Pac-Man nas contribuições do GitHub"
      src="https://raw.githubusercontent.com/Lucas7721/Lucas7721/output/pacman-contribution-graph.svg"
    />
  </picture>
</p>
