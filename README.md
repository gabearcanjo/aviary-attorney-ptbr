# Tradução PT-BR de Aviary Attorney

Tradução não-oficial em português brasileiro para **Aviary Attorney**.

Este repositório/distribuição foi preparado para aplicar a tradução sobre a cópia original do jogo, sem redistribuir o jogo completo.

## Conteúdo

- `aplicar_traducao_package_nw.ps1`
  Script que aplica a tradução ao `package.nw` original do usuário.
- `package/`
  Arquivos modificados pela tradução.
- `LEIA-ME_INSTALACAO.txt`
  Instruções rápidas de instalação.
- `STATUS_E_LIMITACOES.txt`
  Estado atual da tradução e limitações conhecidas.
- `GUIA_STEAM_PTBR.md`
  Texto-base para publicação do guia da Steam.

## Instalação

1. Feche o jogo.
2. Baixe o `.zip` da release.
3. Extraia o conteúdo em qualquer pasta.
4. Execute `aplicar_traducao_package_nw.ps1`.
5. Informe a pasta principal do Aviary Attorney quando o script pedir.
6. O script criará um backup do `package.nw` original e aplicará a tradução.

## Como reverter

1. Feche o jogo.
2. Apague o `package.nw` traduzido.
3. Renomeie o backup `package.backup_ptbr_*.nw` para `package.nw`.

## Observações

- Esta tradução foi testada na versão da Steam usada durante o projeto.
- Alguns assets gráficos foram mantidos no original em inglês por estabilidade técnica.
- A frase `"My name is John Smith."` foi mantida no original por contexto da cena.

## Limitações conhecidas

Mantidos no original:

- `Click to begin`
- `Paused`
- `Skip`
- créditos iniciais

## Créditos

- Tradução e revisão: projeto da comunidade
- Apoio técnico e empacotamento: Codex + Claude
