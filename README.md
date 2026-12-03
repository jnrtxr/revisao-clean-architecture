# revisao-clean-architecture

Skill para Claude que revisa código quanto a Clean Code, SOLID, Clean Architecture e Onion Architecture. Ela verifica se as dependências apontam para dentro, checa os princípios SOLID e aponta pontos de Clean Code, indicando arquivo, linha e uma sugestão de correção.

## O que a skill verifica

- **Regra de dependência**: imports de frameworks, ORM ou SDKs dentro do domínio e da aplicação.
- **SOLID**: responsabilidade única, aberto/fechado, substituição de Liskov, segregação de interfaces e inversão de dependência.
- **Clean Code**: nomes vagos, funções longas, duplicação, efeitos colaterais escondidos e tratamento de erro frágil.

Os achados são ordenados por severidade (alta, média ou baixa). Mudanças de estilo que um linter já resolve ficam de fora.

## Como usar

Envie o código a ser revisado (arquivos colados, uma pasta ou o link do repositório) e peça uma revisão de arquitetura. Por exemplo:

> Revise este projeto quanto a Clean Architecture e SOLID.

A skill não reescreve o código inteiro. Se você pedir a refatoração, ela faz uma mudança por vez e explica cada uma.

## Instalação

Copie a pasta `revisao-clean-architecture/` (que contém o `SKILL.md`) para o local de skills do seu ambiente, ou importe o arquivo `.skill` pela interface, se a sua organização permitir.

## Licença

Defina a licença antes de publicar. (MIT, por exemplo.)
