# Fogão Acessível: Interface Inclusiva

Site estático (HTML + CSS inline, sem JavaScript) desenvolvido para a disciplina de Desenvolvimento para Internet I. Apresenta uma proposta de interface acessível para um fogão de 4 bocas, pensada para diferentes tipos de deficiência e necessidades específicas (baixa visão, daltonismo, deficiência auditiva, cadeirantes, nanismo e gigantismo).

## Como visualizar

Basta abrir o arquivo `index.html` em qualquer navegador. Não é necessário servidor, instalação ou build: é um site 100% estático.

## Estrutura do projeto

```
fogao-acessivel/
├── index.html                  # site (HTML + CSS inline)
├── img/
│   └── interface-fogao.png     # ilustração original da nova interface
├── audio/
│   └── bipe-confirmacao.mp3    # som de confirmação usado como exemplo no manual
└── video/
    └── demo-uso.mp4            # vídeo curto, com legendas, demonstrando o uso
```

## Conteúdo do site

1. **Apresentação do projetista** — autoria e papel do design empático na proposta.
2. **Nova interface do fogão** — imagem da interface e explicação do conceito, das necessidades atendidas e dos princípios de usabilidade e acessibilidade aplicados (heurísticas de Nielsen, uso de cor + forma + número + braille + som).
3. **Manual de utilização** — explicação dos comandos, passo a passo para acender uma boca e ajustar a temperatura, dicas de segurança, e recursos de áudio/vídeo como reforço de acessibilidade.

## Requisitos técnicos atendidos

- HTML semântico, sem uso de JavaScript ou frameworks externos.
- Estilização feita **exclusivamente com CSS inline** (atributo `style`).
- Conteúdo e imagem da interface originais, criados pelo autor.
