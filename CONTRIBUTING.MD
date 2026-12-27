# Guia de Contribuição — CODE JR Landing Page

Obrigado pelo interesse em contribuir com a landing page oficial da CODE Empresa Júnior!

Este documento estabelece as diretrizes, os padrões e o fluxo de trabalho para contribuir com o projeto. Nosso objetivo é manter uma base de código organizada, acessível, consistente e sustentável, incentivando a colaboração e o desenvolvimento técnico dos membros.

---

## 1. Sobre o Projeto

A landing page da CODE Empresa Júnior é a presença institucional da organização na web. Seu objetivo é apresentar a empresa, seus serviços, projetos, valores e canais de contato.

O projeto utiliza:

- **React:** construção da interface.
- **TypeScript:** tipagem estática e segurança do código.
- **Vite:** ambiente de desenvolvimento e build.

Toda contribuição deve respeitar a identidade visual da CODE, a experiência dos usuários e os padrões de qualidade estabelecidos pelo projeto.

## 2. Como Contribuir

Existem diversas maneiras de contribuir:

- Implementar novas funcionalidades.
- Corrigir bugs e comportamentos inesperados.
- Melhorar a interface e a experiência do usuário (UI/UX).
- Aprimorar a responsividade.
- Melhorar a acessibilidade.
- Otimizar o desempenho.
- Refatorar código existente.
- Melhorar a documentação.
- Identificar problemas e sugerir melhorias.

Não é necessário implementar código para contribuir. Relatos de problemas e sugestões também são importantes.

## 3. Preparando o Ambiente

### 3.1. Pré-requisitos

Antes de começar, certifique-se de possuir:

- Git instalado.
- Node.js em uma versão compatível com o projeto.
- npm ou outro gerenciador de pacotes adotado pelo repositório.
- Editor de código de sua preferência.

### 3.2. Fork do repositório

1. Acesse o repositório oficial.
2. Clique em **Fork** para criar uma cópia em sua conta.
3. Clone seu fork:

```bash
git clone https://github.com/SEU-USUARIO/codejr-landing_page.git
```

4. Entre no diretório:

```bash
cd codejr-landing_page
```

5. Instale as dependências:

```bash
npm install
```

6. Inicie o ambiente de desenvolvimento:

```bash
npm run dev
```

Consulte o `package.json` para verificar os scripts disponíveis e as instruções específicas do projeto.

## 4. Fluxo de Desenvolvimento

Adotamos um fluxo baseado em branches e Pull Requests (PRs).

Evite trabalhar diretamente na branch principal (`main`).

### 4.1. Atualize sua branch principal

Antes de iniciar uma contribuição, sincronize seu fork com o repositório original:

```bash
git remote add upstream https://github.com/Code-EJ/codejr-landing_page.git
git fetch upstream
git checkout main
git merge upstream/main
```

Caso o remote `upstream` já exista, não é necessário adicioná-lo novamente.

### 4.2. Crie uma branch

Cada contribuição deve ser desenvolvida em uma branch própria.

Utilize os seguintes prefixos:

| Prefixo     | Finalidade                   |
| ----------- | ---------------------------- |
| `feat/`     | Novas funcionalidades        |
| `fix/`      | Correções de bugs            |
| `docs/`     | Documentação                 |
| `style/`    | Ajustes visuais e formatação |
| `refactor/` | Refatoração de código        |
| `perf/`     | Melhorias de desempenho      |
| `test/`     | Testes                       |
| `chore/`    | Manutenção e configurações   |

Exemplos:

```bash
git checkout -b feat/contact-section
git checkout -b fix/mobile-navigation
git checkout -b docs/update-readme
```

Prefira nomes curtos, objetivos e em inglês.

### 4.3. Desenvolva sua contribuição

Durante o desenvolvimento:

- Mantenha o código organizado e legível.
- Respeite os padrões já utilizados no projeto.
- Evite alterações que não estejam relacionadas à sua tarefa.
- Reutilize componentes sempre que possível.
- Evite duplicação de código.
- Priorize soluções simples e sustentáveis.
- Não introduza dependências sem justificativa.
- Não envie arquivos temporários, credenciais ou informações sensíveis.

## 5. Padrões de Código

### 5.1. TypeScript

- Utilize tipagem explícita quando necessário.
- Evite o uso de `any`.
- Prefira interfaces e tipos reutilizáveis.
- Evite duplicação de definições.
- Trate corretamente valores potencialmente nulos ou indefinidos.

### 5.2. React

- Prefira componentes pequenos e reutilizáveis.
- Utilize componentes funcionais e Hooks.
- Evite componentes excessivamente complexos.
- Mantenha responsabilidades bem definidas.
- Evite lógica de negócio desnecessariamente acoplada à apresentação.

### 5.3. Interface e experiência

Toda alteração visual deve considerar:

- Identidade visual da CODE.
- Consistência entre componentes.
- Responsividade em diferentes dispositivos.
- Hierarquia visual.
- Contraste e legibilidade.
- Acessibilidade.
- Experiência de navegação.

### 5.4. Responsividade

As interfaces devem funcionar adequadamente em:

- Smartphones.
- Tablets.
- Notebooks.
- Monitores de diferentes resoluções.

Não considere uma funcionalidade concluída sem verificar seu comportamento em diferentes tamanhos de tela.

## 6. Commits

Utilizamos como referência o padrão **Conventional Commits**.

Estrutura:

```text
<tipo>(<escopo>): <descrição>
```

Tipos recomendados:

| Tipo       | Utilização                                                   |
| ---------- | ------------------------------------------------------------ |
| `feat`     | Nova funcionalidade                                          |
| `fix`      | Correção                                                     |
| `docs`     | Documentação                                                 |
| `style`    | Formatação ou ajustes visuais sem alteração de comportamento |
| `refactor` | Refatoração                                                  |
| `perf`     | Desempenho                                                   |
| `test`     | Testes                                                       |
| `chore`    | Manutenção                                                   |

Exemplos:

```bash
git commit -m "feat: add contact section"
git commit -m "fix: correct mobile navbar behavior"
git commit -m "style: improve hero section spacing"
git commit -m "docs: update contribution guidelines"
```

Boas práticas:

- Escreva mensagens objetivas.
- Utilize o inglês nas mensagens de commit.
- Evite commits que agrupem alterações sem relação entre si.
- Prefira commits pequenos e semanticamente organizados.

## 7. Pull Requests

Toda contribuição deve ser enviada por meio de um Pull Request direcionado à branch `main`.

### 7.1. Antes de abrir um PR

Verifique se:

- [ ] A contribuição está relacionada a uma necessidade real.
- [ ] O código segue os padrões do projeto.
- [ ] Não existem alterações desnecessárias.
- [ ] As dependências foram justificadas.
- [ ] A aplicação funciona localmente.
- [ ] A interface foi verificada em diferentes resoluções.
- [ ] Não foram adicionadas credenciais ou informações sensíveis.
- [ ] Os testes e verificações disponíveis foram executados.

### 7.2. Descrição do Pull Request

Todo PR deve apresentar:

- **Contexto:** qual problema ou necessidade motivou a alteração?
- **Solução:** o que foi implementado?
- **Alterações:** quais partes do projeto foram modificadas?
- **Validação:** como a implementação foi testada?
- **Evidências:** capturas de tela ou gravações, quando houver alterações visuais.

### 7.3. Revisão

Os Pull Requests estarão sujeitos à revisão dos responsáveis pelo projeto.

Durante a revisão, serão avaliados:

- Qualidade e legibilidade do código.
- Aderência aos requisitos.
- Consistência arquitetural.
- Responsividade e acessibilidade.
- Possíveis regressões.
- Qualidade da implementação.

Um PR poderá receber solicitações de alterações antes de ser aprovado.

**Não faça merge do próprio PR sem autorização dos responsáveis pelo repositório.**

## 8. Relato de Bugs

Ao identificar um problema, abra uma Issue no GitHub.

Inclua:

1. Título objetivo.
2. Descrição do problema.
3. Passos para reproduzir.
4. Comportamento esperado.
5. Comportamento observado.
6. Navegador e dispositivo utilizados, quando relevantes.
7. Capturas de tela, quando aplicável.

Antes de abrir uma nova Issue, verifique se o problema já foi registrado.

## 9. Sugestões de Melhorias

Sugestões de funcionalidades, melhorias visuais ou mudanças técnicas são bem-vindas.

Apresente:

- Qual é a necessidade identificada?
- Qual é o benefício esperado?
- Como a proposta poderia ser implementada?
- Existem possíveis impactos em outras partes do projeto?

Mudanças maiores devem ser discutidas antes do início da implementação.

## 10. Comunicação e Colaboração

Esperamos que todos os colaboradores:

- Mantenham uma comunicação respeitosa e profissional.
- Sejam abertos a feedbacks.
- Justifiquem decisões técnicas quando necessário.
- Compartilhem conhecimento.
- Evitem alterações conflitantes com o trabalho de outros colaboradores.
- Comuniquem impedimentos e dificuldades.
- Respeitem as decisões técnicas aprovadas para o projeto.

O objetivo é construir um ambiente colaborativo no qual todos possam aprender e contribuir.

## 11. Segurança

Nunca inclua no repositório:

- Senhas.
- Tokens de acesso.
- Chaves de API.
- Credenciais de serviços.
- Dados pessoais ou informações confidenciais.

Caso identifique uma vulnerabilidade, evite publicar detalhes sensíveis em uma Issue pública. Comunique o problema diretamente aos responsáveis pelo repositório.

## 12. Reconhecimento

Toda contribuição relevante é importante para a evolução do projeto.

Os colaboradores poderão ter suas contribuições reconhecidas por meio do histórico de commits, Pull Requests e demais registros públicos do GitHub.

---

## 13. Considerações Finais

A landing page da CODE é um projeto colaborativo e representa a identidade da nossa organização.

Cada contribuição deve buscar melhorar a qualidade do produto, fortalecer nossa presença digital e proporcionar uma experiência cada vez melhor aos visitantes.

Não importa o nível de experiência: todos podem contribuir, aprender e crescer durante o processo.

**Obrigado por fazer parte da construção da CODE! 💜**

---

_CODE[] Jr. — Transformando ideias em soluções tecnológicas._
