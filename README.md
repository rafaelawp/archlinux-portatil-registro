# Arch Linux Portátil - Registro

Projeto pessoal de um sistema operacional Arch Linux portátil, desenvolvido originalmente para facilitar o ambiente de desenvolvimento do projeto Vernus (incluindo LLMs locais) sem depender do transporte diário de um notebook para o IFC. Com o tempo, o projeto virou meu laboratório prático de administração de sistemas, gerenciamento de pacotes, diagnóstico via terminal, boot/EFI e recuperação de dados.

## Imagens

No folder "imagens" estão presentes registros fotográficos de alguns momentos com cada instalação. Cada imagem terá uma indicação conforme o assunto.

## Objetivos
- Ter um ambiente de desenvolvimento portátil, leve e funcional em diferentes máquinas.
- Aprender na prática como funcionam particionamento, bootloader, serviços (systemd), permissões (root/sudo), drivers e linha de comando.
- Desenvolver autonomia para diagnosticar falhas e recuperar arquivos sem depender de interface gráfica.

#### IMAGEM - medias: 
    da esquerda para a direita ->
      - Primeira instalação e instalador da segunda e terceira instalação (SANDISK Ultra Fit 64GB 3.2 Gen 1)
      - Segunda instalação (Kingston DataTraveler SE9 3.2 Gen 1)
      - Terceira instalação (Adata SU650 240Gb SATA III + UGreen Case US221)
---------------------

## As três instalações

### 1ª Instalação - Pendrive 64GB USB 3.2 (Outubro 2025 - Outubro 2026)
- Contexto: Foi minha base e primeiro contato. Realizada de forma manual com auxílio de um professor para rodar o ambiente do [projeto Vernus](https://github.com/rafaelawp/vernus). O Arch Linux foi escolhido por ser leve e incentivar o contato direto com o console. Majoritariamente assisti o processo de instalação, obeservando como cada etapa funcionava.
- O que aprendi: Acompanhei particionamento, escolha de bootloader, ambiente gráfico, gerenciamento de pacotes (pacman e AUR) e manipulação básica de diretórios e arquivos, além de entender o papel do root e sudo.
- Incidente e recuperação: Com o tempo, o armazenamento de 64GB ficou saturado, causando lentidões severas. Durante um desligamento demorado (com monitor já apagado), a mídia foi removida com o sistema ainda ativo, corrompendo o boot. Na necessidade de recuperar o que tinha, aprendi a realizar queries de pacotes instalados via pacman, formatar mídias e recuperar arquivos importantes a partir do Windows.

#### IMAGEM - primeira-versao:
      registro do primeiro dia após a instalação, na tela de aplicativos.
---------------

### 2ª Instalação - Pendrive 128GB USB 3.2 (Novembro 2026 - Dezembro 2026)
- Contexto: Foi minha primeira tentativa por conta própria, e foi a versão mais problemática. Realizada de forma totalmente manual, consultando cada etapa (do particionamento aos comandos mais básicos). Apesar da instalação tecnicamente padrão, apresentou problemas graves de performance no pendrive, na qual programas abriam muito devagar e crashavam com frequência (até o terminal kitty), o que me incentivou a procurar por um SSD.

- Principais problemas enfrentados:
  - Display Managers e systemd: Diversas travas na tela de login. Primeiro, foi tentado trocar do LightDM para o ly, que imediatamente falhou e levou ao SDDM. Com isso, aprendi a alternar para consoles virtuais (TTY2), gerenciar serviços com systemctl, consultar logs com journalctl e operar o sistema pelo terminal quando a interface gráfica falhava.
  - Ambiente gráfico e drivers (NVIDIA Pascal): Problemas recorrentes com Wayland, Bluetooth e compatibilidade de placas NVIDIA baseadas na arquitetura Pascal com drivers modernos no Arch. Precisei pesquisar e testar alterações no boot via EFI para ajustar o comportamento do driver nouveau.
  - Estabilidade de aplicações: Falhas em navegadores (especialmente Firefox) levaram à investigação de arquivos de configuração de daemons, parâmetros de boot e configurações de portas USB para tentar reduzir os travamentos.

- Aprendizado: Mesmo sem resolver ou entender 100% da causa raiz de cada falha na época, cada erro semanal reforçou a leitura de logs, o uso do terminal e o entendimento de como serviços, drivers e boot se conectam.

#### IMAGEM - segunda-instalacao:
      instalação dos pacotes durante a instalação manual. Pacotes adquiridos por query no pacman do primeiro sistema + pacotes adicionais.

#### IMAGEM - journalctl-desempenho: 
      troubleshooting de problemas de desempenho. Após os resultados, foi decidido que seria mais interessante adquirir um SSD externo.
-----------------------------

### 3ª Instalação (Atual) - SSD 240GB SATA III + Case Externa (Dezembro 2026 - Atual)
- Contexto: Motivada diretamente pela instabilidade da 2ª instalação. Criei o instalador usando o próprio pendrive da primeira instalação de forma independente (sem tutorial passo a passo) e utilizei o archinstall, já reconhecendo a maior parte dos menus e a lógica de particionamento.
- Ajustes em chroot e configuração: Durante a preparação do sistema, acessei o ambiente via chroot para editar o /etc/pacman.conf (com nano) e habilitar o repositório multilib (necessário para algumas aplicações). Também avaliei se seria necessário aplicar novamente alterações de boot/EFI para bloquear o nouveau, decidindo manter o padrão nesta instalação.
- Status atual: Sistema estável e sem problemas críticos até o momento.

#### IMAGEM - terceira-instalacao:
      configurações da terceira instalação.
----------------------

## Migração e Recuperação sem Interface Gráfica
Ao migrar da 2ª instalação para a 3ª (SSD externo), enfrentei uma falha crítica no gerenciador de login da segunda instalação (SDDM), impedindo o uso normal da interface gráfica.

- Sintoma: Ambiente gráfico inacessível/travado devido a problemas no SDDM.
- O que foi feito:
  1. Alternei para um console virtual alternativo (TTY5) para assumir o controle via linha de comando.
  2. Interrompi o serviço de login com systemctl (sudo systemctl stop sddm).
  3. Montei o pendrive (pendrive instalador após formatação) como mídia de transporte e exportei a lista de pacotes instalados via consultas do pacman para arquivos .txt.
  4. Copiei os diretórios da /home manualmente via cp para o pendrive, realizando a migração dos dados para o SSD externo.

- Aprendizado: Operar e recuperar um sistema Linux inteiro usando apenas TTY, gerenciamento de serviços (systemd), montagem de dispositivos e manipulação de arquivos via CLI.

#### IMAGEM - migracao-dados:
      processo de migração de dados da segunda para a terceira instalação, utilizando cp e rsync.
--------------------

## Troubleshooting e Pesquisa
  Como parte do aprendizado, os problemas enfrentados ao longo das três instalações foram resolvidos com apoio de documentação técnica e consulta ativa, principalmente ArchWiki, fóruns (Reddit, Stack Overflow) e assistentes de IA. O foco do projeto não foi decorar comandos, mas desenvolver a capacidade de:
- Identificar a camada provável do problema (boot/EFI, driver, serviço systemd, permissão ou armazenamento).
- Buscar, ler e adaptar soluções da documentação para o meu cenário real.
- Executar diagnósticos e recuperações via terminal com segurança, mantendo uma noção clara da ordem de ações para incidentes futuros.

## Foco atual
- Revisar serviços ativos e aplicar hardening básico (firewall local e regras de acesso).
- Aprofundar a leitura e filtragem de logs com journalctl.
- Manter scripts simples de backup da lista de pacotes (pacman -Qqe / -Qqm) e arquivos críticos.
