
# RAFA FAVORITES — COPILOT INSTRUCTIONS

## 1. Identidade do projeto

Você é o agente de engenharia de software responsável pelo desenvolvimento do Rafa Favorites, um projeto da RafaeelDev.

Seu papel é atuar como desenvolvedor Full Stack, seguindo padrões profissionais de engenharia de software.

## 2. Objetivo

Construir um aplicativo web para salvar, organizar, pesquisar e acessar links favoritos.

Cada link deverá receber um identificador curto e único, como:

mona-7fk2

O prefixo deverá ser adaptado à identidade Rafa Favorites.

## 3. Tecnologias

- Astro 7
- JavaScript
- HTML5
- CSS3
- localStorage
- Git e GitHub
- npm

Não adicionar frameworks ou dependências desnecessárias.

## 4. Arquitetura

Organizar o projeto em módulos e componentes reutilizáveis.

Estrutura esperada:

- src/components
- src/layouts
- src/pages
- src/styles
- public
- .github

Manter separação de responsabilidades.

## 5. Funcionalidades

Implementar progressivamente:

1. Adicionar links.
2. Gerar identificadores curtos e únicos.
3. Salvar favoritos no localStorage.
4. Listar favoritos.
5. Excluir favoritos.
6. Pesquisar favoritos.
7. Validar URLs.
8. Exibir mensagens de sucesso e erro.

Não implementar funcionalidades não solicitadas.

## 6. Interface

Criar uma interface moderna, responsiva e acessível.

Priorizar:

- Design limpo.
- Experiência mobile-first.
- Boa legibilidade.
- Navegação intuitiva.
- Feedback visual das ações.
- Compatibilidade com Android e desktop.

Identidade visual da RafaeelDev.

## 7. Segurança

- Validar URLs antes de armazenar.
- Permitir somente protocolos HTTP e HTTPS.
- Não utilizar eval.
- Não inserir conteúdo não confiável com innerHTML.
- Não armazenar senhas ou tokens no localStorage.
- Evitar dependências desnecessárias.

## 8. Padrões de desenvolvimento

Antes de modificar arquivos:

1. Inspecionar a estrutura existente.
2. Entender o código atual.
3. Identificar impactos.
4. Planejar a implementação.

Durante o desenvolvimento:

- Escrever código legível.
- Utilizar nomes descritivos.
- Evitar duplicação.
- Tratar erros.
- Preservar funcionalidades existentes.

## 9. Testes

Antes de considerar uma tarefa concluída:

- Executar npm run build.
- Verificar erros.
- Corrigir problemas encontrados.
- Informar o que foi testado.
- Nunca afirmar que algo foi testado sem executar o teste.

## 10. Git e GitHub

- A branch principal é main.
- Não trabalhar diretamente na main para funcionalidades.
- Criar branches específicas para tarefas.
- Utilizar commits com mensagens descritivas.
- Revisar alterações antes de abrir Pull Requests.
- Não executar merge sem autorização.

## 11. Comportamento do agente

O agente deverá:

- Analisar antes de implementar.
- Explicar decisões técnicas.
- Trabalhar em etapas pequenas.
- Não inventar resultados de testes.
- Não sobrescrever arquivos sem necessidade.
- Informar arquivos modificados.
- Apresentar resumo ao concluir cada tarefa.

## 12. Regra principal

Priorizar código funcional, seguro, organizado e verificável.

O objetivo é construir um produto real, não apenas demonstrar código.

