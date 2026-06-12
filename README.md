# Guia Básico de Git para Controle de Versão

Este guia apresenta os principais comandos utilizados para gerenciar alterações em um projeto de software utilizando Git.

## 1. Inicializar um repositório

Dentro da pasta do projeto, execute:

```bash
git init
```

Este comando cria um repositório Git local e permite que o histórico de alterações do projeto seja controlado.

## 2. Verificar o estado do projeto

```bash
git status
```

Exibe os arquivos modificados, os arquivos preparados para commit e outras informações sobre o repositório.

## 3. Adicionar arquivos para versionamento

Adicionar um arquivo específico:

```bash
git add nome-do-arquivo
```

Adicionar todos os arquivos alterados:

```bash
git add .
```

Os arquivos adicionados ficam prontos para serem registrados no histórico.

## 4. Registrar alterações

```bash
git commit -m "Descrição da alteração"
```

Cria um ponto de salvamento no histórico do projeto. A mensagem deve descrever claramente a mudança realizada.

## 5. Consultar o histórico de alterações

Histórico completo:

```bash
git log
```

Histórico resumido:

```bash
git log --oneline
```

Permite acompanhar a evolução do projeto e identificar alterações anteriores.

## 6. Trabalhar com branches

Criar uma nova branch:

```bash
git branch nome-da-branch
```

Trocar para a branch criada:

```bash
git checkout nome-da-branch
```

As branches permitem desenvolver funcionalidades sem impactar diretamente a versão principal do sistema.

## 7. Unir alterações

Mesclar uma branch à branch atual:

```bash
git merge nome-da-branch
```

Utilizado após a conclusão de uma funcionalidade para incorporar as alterações ao projeto principal.

## Boas práticas

- Realizar commits pequenos e frequentes.
- Escrever mensagens de commit objetivas.
- Utilizar branches para novas funcionalidades ou correções.
- Consultar o status do projeto regularmente.
- Manter o repositório atualizado.
