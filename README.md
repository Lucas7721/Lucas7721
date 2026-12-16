# Lucas Soares

Desenvolvedor back-end Python. Trabalho com automação, coleta de dados e processamento de mídia.

<p>
  <a href="https://www.linkedin.com/in/lucas-soares-77054b30b/">
    <img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/Lucas7721?tab=repositories">
    <img alt="Repositórios" src="https://img.shields.io/badge/Repositórios-111111?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

## Sobre mim

Sou desenvolvedor back-end e estudo Ciência da Computação. Trabalho quase sempre com Python, em captura de dados por HTTP, integração com APIs, web scraping e processamento de vídeo.

Muitos dos sistemas em que trabalhei dependem de serviços externos. A sessão expira, a resposta da API muda, a conexão cai no meio do processo. Por isso, dou bastante atenção a tratamento de falhas, logs e testes.

Também trabalho em projetos full stack com TypeScript, da API à interface, e faço aplicativos desktop e Android quando o projeto pede.

## Experiência

### Captura HTTP e integração com APIs

Integro sistemas direto com APIs e cuido da autenticação, dos cookies e da renovação das sessões. Já troquei vários fluxos que dependiam de um navegador aberto por requisições HTTP. Também trabalho com captura e download de streams HLS e DASH, ao vivo e sob demanda.

### Web scraping e automação

Coleto dados com requisições HTTP, Playwright ou Selenium, conforme o que o site exige. Isso inclui lidar com paginação, limites de coleta e itens duplicados até chegar a dados estruturados para exportar. Para tarefas manuais, costumo criar ferramentas de linha de comando.

### Investigação técnica e formatos de mídia

- Analiso tráfego HTTP para entender APIs com pouca ou nenhuma documentação.
- Conheço a estrutura interna de vídeos em streaming: manifestos, segmentos, faixas e MP4 fragmentado.
- Tenho noções práticas de criptografia, tokens e certificados, que uso para integrar sistemas.

Quando um problema é difícil, investigo até achar a causa e documento o que descobri.

### Confiabilidade

Registro o motivo de cada erro, para que uma falha não passe em silêncio. Se um processo é interrompido, ele deve continuar de onde parou, sem refazer o que já terminou. Também controlo execuções simultâneas para que um processo não atrapalhe o outro.

### Arquitetura, código limpo e testes

Organizo projetos com DDD e arquitetura hexagonal. Já refatorei bastante código legado, tirando duplicações e fluxos que ninguém mais usava. Testo com Pytest, verifico tipos com mypy e padronizo o código com Ruff.

### Dados e armazenamento

Trabalho em projetos que usam PostgreSQL para controlar tarefas, estados e resultados, e AWS S3 para enviar e recuperar arquivos.

### Ambientes, redes e acesso remoto

Configuro computadores Windows para acesso remoto com SSH, VPN e área de trabalho remota. Escrevo scripts em PowerShell para atualizar várias máquinas, coletar logs e descobrir problemas de rede. Se o projeto exige um ambiente específico, uso Android Studio, emulador Android ou máquinas virtuais.

## Projetos públicos

### [Kwai Collector](https://github.com/Lucas7721/VoxRadar_technical_challenges/tree/solution/kwai-nivel1-lucas7721-ddd)

Ferramenta de linha de comando que coleta posts e comentários públicos do Kwai e exporta em JSON. Foi minha solução para um desafio técnico.

Dá para buscar por palavra-chave, por perfil ou pelos comentários de uma postagem. A coleta é feita por HTTP, sem login nem navegador, e o código segue DDD com Ports & Adapters.

`Python` `HTTPX` `Pydantic` `Typer` `Pytest`

### [App Metric](https://github.com/Lucas7721/App-metric)

Aplicativo desktop que segue um objeto em um vídeo e mede a velocidade, a distância percorrida e a eficiência da trajetória. O rastreamento usa os algoritmos CSRT e KCF do OpenCV.

No final, ele gera o vídeo processado, um CSV com a trajetória e um relatório em texto.

`Python` `OpenCV` `CustomTkinter`

### [MedAlert24](https://github.com/Lucas7721/App-MedAlert24)

Aplicação full stack para controlar os medicamentos de várias pessoas em uma só conta. Cada pessoa tem um perfil com agenda diária, medicamentos e histórico de doses.

O projeto é um monorepo em que a API e a interface compartilham tipos e regras. O login usa JWT, e os dados são validados com Zod.

`TypeScript` `React` `Express` `SQLite` `Tailwind CSS`

## Projetos privados e colaborações

### AI Race Tycoon

Jogo de simulação e gestão que estou desenvolvendo na Godot. O jogador administra um laboratório de inteligência artificial: contrata funcionários, aceita contratos, investe em pesquisa e infraestrutura e lança modelos de IA.

O jogo tem economia própria, laboratórios rivais, um mercado que muda com o tempo, eventos e condições de vitória. O código é dividido por funcionalidade, com as regras separadas das telas, e já tem sistema de salvamento.

`Godot` `GDScript`

### Plataforma de acompanhamento estético

Projeto em equipe para acompanhar pacientes antes e depois de procedimentos. Desenvolvi a API, com sessões, permissões, agenda e auditoria, e liguei o front-end a ela, já que antes os dados ficavam salvos no navegador.

Também criei o envio de mensagens e de retornos da profissional aos pacientes e empacotei o sistema como aplicativo instalável para Windows.

`TypeScript` `Fastify` `SQLite` `React` `Electron`

### App Android para tradução de mangás

Projeto em equipe. O app envia os capítulos baixados no celular para um servidor de tradução e depois troca o original pela versão traduzida.

A fila fica salva no aparelho e retoma traduções que já foram enviadas. O envio e o download são feitos em streaming, sem carregar o arquivo inteiro na memória. Antes de substituir um capítulo, o app valida o arquivo novo e faz backup do original.

`TypeScript` `React` `Capacitor` `Java`

## Ferramentas para o dia a dia

Quando uma tarefa fica repetitiva, costumo criar uma ferramenta para ela. Fiz extensões próprias para Chrome e Edge, que uso para agilizar o que faço no navegador, e um transcritor local que converte lotes de áudios e vídeos em texto com Whisper. Ele roda em GPU ou CPU e não envia os arquivos para nenhum serviço externo.

`JavaScript` `Manifest V3` `Python` `Whisper` `PowerShell`

## Tecnologias

### Back-end e dados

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

### Automação, vídeo e IA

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

### Interfaces e ferramentas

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
