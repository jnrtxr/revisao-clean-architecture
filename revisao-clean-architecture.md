---
name: "revisao-clean-architecture"
description: "Revisa código quanto a Clean Code, SOLID, Clean Architecture e Onion Architecture (regra de dependência), apontando violações com localização e sugestão de correção."
---

# Revisão de Clean Code, SOLID e Arquitetura em Camadas

Use esta skill quando o usuário pedir para revisar, avaliar ou verificar se um projeto ou trecho de código segue Clean Code, SOLID, Clean Architecture ou Onion Architecture. Também vale quando perguntarem se o código "tem arquitetura de onion" ou se está bem estruturado.

## Passo 1: entender o escopo

- Confirme o que será revisado: arquivos colados, pastas, um repositório inteiro ou um módulo específico.
- Se o usuário não indicar a linguagem, identifique-a pelos arquivos.
- Se o projeto for grande, comece pela estrutura de pastas e pelos arquivos de entrada (rotas, controllers, casos de uso, configuração de injeção de dependência).

## Passo 2: mapear as camadas

Antes de julgar qualquer arquivo, identifique as camadas. Classifique cada pasta ou arquivo em uma destas categorias:

- **Domínio** (entidades, value objects, regras de negócio puras)
- **Aplicação** (casos de uso, serviços de aplicação, portas/interfaces)
- **Infraestrutura** (banco de dados, ORM, clientes HTTP, filas, sistema de arquivos)
- **Apresentação** (controllers, rotas, views, CLI, DTOs de entrada/saída)

Se o projeto não tiver separação clara, registre isso como achado principal, sem tentar encaixá-lo à força em um modelo.

## Passo 3: verificar a regra de dependência

Esta é a verificação mais importante das arquiteturas em camadas. As dependências devem apontar para dentro: Apresentação e Infraestrutura podem depender de Aplicação e Domínio, mas o contrário não.

Procure por:

- Imports de framework web, ORM, biblioteca HTTP ou SDK de nuvem dentro de Domínio ou Aplicação.
- Entidades anotadas com atributos de persistência (por exemplo, anotações de ORM) quando o projeto declara separação entre modelo de domínio e modelo de persistência.
- Casos de uso que instanciam diretamente repositórios concretos, em vez de receberem uma interface.
- Domínio que lê variáveis de ambiente, configurações ou chamadas de rede.

Cada violação deve ser reportada com o caminho do arquivo, a linha e o import ou trecho responsável.

## Passo 4: verificar SOLID

- **Responsabilidade Única**: classes ou funções que misturam validação, regra de negócio, persistência e formatação de resposta. Sinal comum: a classe tem motivos diferentes para mudar.
- **Aberto/Fechado**: `if/else` ou `switch` longos sobre tipos que tendem a crescer, onde um novo caso exige editar código existente.
- **Substituição de Liskov**: subclasses que lançam exceções inesperadas, ignoram métodos herdados ou estreitam pré-condições.
- **Segregação de Interfaces**: interfaces com muitos métodos, em que implementações deixam métodos vazios ou lançam `NotImplementedError`.
- **Inversão de Dependência**: construção direta de dependências (`new` ou equivalente) dentro de casos de uso e serviços, sem injeção pelo construtor.

Não reporte SOLID como violação só porque há uma classe grande ou um `if`. Confirme que existe um problema real de manutenção ou acoplamento.

## Passo 5: verificar Clean Code

- Nomes vagos (`data`, `info`, `temp`, `handler2`, `process`) ou que escondem intenção.
- Funções longas, com vários níveis de abstração misturados, ou com muitos parâmetros.
- Duplicação de lógica relevante (não de duas linhas parecidas por acaso).
- Efeitos colaterais escondidos em funções com nomes de consulta (por exemplo, `getUser` que também grava no banco).
- Tratamento de erro que engole exceções ou retorna `null` sem contrato claro.
- Comentários que repetem o código em vez de explicar o porquê.

Evite apontar preferências de estilo que um linter já resolve. Priorize o que dificulta entender ou mudar o código.

## Passo 6: classificar os achados

Para cada achado, indique:

- **Severidade**: alta (quebra a regra de dependência ou dificulta testes e mudanças essenciais), média (acoplamento ou responsabilidade mal distribuída), baixa (legibilidade, nomes, pequenas duplicações).
- **Local**: arquivo e linha.
- **Problema**: uma frase dizendo o que está errado e por quê.
- **Sugestão**: a correção mais simples que resolve o problema, com exemplo curto quando ajudar.

Ordene do mais grave para o menos grave.

## Passo 7: formato da resposta

1. Um parágrafo de resumo: o projeto segue ou não uma arquitetura em camadas, e qual é o principal risco.
2. Lista de achados ordenada por severidade, cada um com local, problema e sugestão.
3. Se houver muitos achados repetidos (por exemplo, o mesmo import de framework em 30 arquivos), agrupe-os em um único item com a lista de arquivos.
4. Um próximo passo sugerido, se houver um natural (como isolar primeiro a camada de domínio).

Não reescreva o código inteiro, a menos que o usuário peça. Se ele pedir a refatoração, faça uma mudança por vez e explique cada uma.

## Limites

- Não afirme que a arquitetura é "onion" ou "clean" sem ter verificado a regra de dependência.
- Se não houver código suficiente para avaliar (por exemplo, só um arquivo isolado), diga o que não pôde ser verificado.
- Se o usuário quiser uma opinião de estilo ou de escolha de framework, responda a isso separadamente da revisão de arquitetura.