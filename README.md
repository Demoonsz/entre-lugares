# Entre Lugares

Experiência digital complementar à produção audiovisual acadêmica **Entre Lugares**, desenvolvida para apresentar o universo da obra e os registros de sua realização.

> Projeto acadêmico de Produção Audiovisual — UNIP. A experiência web reúne narrativa, personagens, fotografia de bastidores e conteúdo em vídeo.

## Sobre o projeto

A proposta é ampliar a experiência do público para além da exibição audiovisual. O visitante pode conhecer a premissa da história, explorar os personagens e descobrir momentos da produção por meio de uma interface interativa com identidade cinematográfica.

## Funcionalidades

- Apresentação da história e fichas interativas dos seis personagens.
- Informações sobre personalidade, participação na narrativa e curiosidades dos personagens.
- Galeria com fotografias dos bastidores, visualização ampliada e navegação entre imagens.
- Vídeo-álbum de bastidores integrado ao YouTube.
- Trilha sonora opcional, com controle de reprodução.
- Layout responsivo para celulares e computadores.
- Animações e suporte à preferência do sistema por movimento reduzido.

## Tecnologias

| Tecnologia | Aplicação |
| --- | --- |
| HTML5 | Estrutura, conteúdo e elementos multimídia |
| CSS3 | Identidade visual, responsividade e animações |
| JavaScript | Navegação, perfis, galeria e controles de mídia |
| YouTube | Reprodução do vídeo-álbum |
| Google Fonts | Tipografia da interface |

As imagens e a trilha sonora estão incorporadas ao arquivo HTML. Não é necessário instalar dependências ou configurar um banco de dados.

## Como acessar

1. Baixe o repositório em **Code → Download ZIP**.
2. Extraia o arquivo ZIP.
3. Abra `index.html` em um navegador atualizado.

Para executar por um servidor local, caso tenha Python 3 instalado:

```bash
git clone https://github.com/Demoonsz/entre-lugares.git
cd entre-lugares
python -m http.server 8000
```

Acesse http://localhost:8000 no navegador. A conexão com a internet é necessária para o vídeo do YouTube e para carregar as fontes externas. A reprodução incorporada pode depender das permissões do vídeo e das políticas do navegador. A música depende de interação do visitante, e a rotação de tela depende do dispositivo.

## Estrutura

- `index.html` — interface, estilos, lógica, conteúdo e mídias incorporadas.
- `README.md` — documentação do projeto.

## Créditos

**Experiência web:** Gustavo Oliveira ([Demoonsz](https://github.com/Demoonsz)).

**Trilha original:** Thaís Gonçalves e Danilo Lima, conforme os créditos apresentados na interface.

A produção audiovisual é um trabalho coletivo. Os créditos da obra e os direitos das imagens, interpretações, trilha e vídeos devem ser respeitados. O acesso ao repositório não implica autorização para reutilizar esses materiais.

## Status

Projeto acadêmico e autoral de experimentação web. Sugestões e problemas técnicos podem ser registrados na aba [Issues](https://github.com/Demoonsz/entre-lugares/issues).

---
Desenvolvido como parte de um portfólio de tecnologia e produção audiovisual.

## Contexto e decisões de criação

O projeto conecta a linguagem audiovisual à experiência digital: a narrativa funciona como ponto de partida para uma navegação não linear, permitindo ao público explorar personagens e bastidores no próprio ritmo.

A interface concentra a experiência em um documento HTML, reduzindo a necessidade de instalação e facilitando a distribuição do material acadêmico.

## Verificação e próximos passos

- Conferir a navegação e a legibilidade em telas pequenas e grandes.
- Validar a reprodução de mídias em navegadores diferentes.
- Manter uma alternativa de acesso externo ao vídeo caso a incorporação não esteja disponível.
- Preservar os créditos de toda a equipe e revisar permissões de divulgação antes de incluir novas mídias.

## Feedback

Sugestões e problemas podem ser registrados em [Issues](https://github.com/Demoonsz/entre-lugares/issues). Ao relatar um problema, informe a versão utilizada, o ambiente, os passos para reproduzir e o resultado esperado. Não inclua dados pessoais ou credenciais.

## Outros projetos do portfólio

- [OpenCore Interativo](https://github.com/Demoonsz/opencore-interativo)
- [Meu Caderno](https://github.com/Demoonsz/caderno)
- [Fluxo](https://github.com/Demoonsz/fluxo)
- [Finance Manager](https://github.com/Demoonsz/finance-manager)

[Perfil de Gustavo Oliveira no GitHub](https://github.com/Demoonsz)
