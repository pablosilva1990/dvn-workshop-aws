---
name: terraform-destroy
description: Executa o destroy de stacks Terraform no projeto. Use esta skill sempre que o usuário pedir para destruir, remover, apagar, limpar ou fazer teardown de infraestrutura Terraform. Quando um nome de stack for passado como argumento (ex: "01-networking-stack-ai"), faz o destroy apenas daquela stack. Quando nenhum argumento for passado, faz o destroy de todas as stacks disponíveis, sempre ignorando a stack de remote backend.
---

## O que esta skill faz

Executa o pipeline completo de destroy para uma ou mais stacks Terraform:

1. `terraform fmt` — formata o código
2. `terraform validate` — valida a configuração
3. `terraform plan -destroy` — gera e exibe o plano de destruição
4. `terraform destroy -auto-approve` — destrói os recursos

## Identificando as stacks

O projeto fica em `/Users/pablosilva/workshop/dvn-workshop-maio/`. As stacks são diretórios na raiz do projeto que:
- Contêm arquivos `*.tf`
- **Não** se chamam `remote-backend` ou qualquer variação (ex: `00-remote-backend`, `remote_backend`, `01-remote-backend-stack-ai`, `00-remote-backend-stack-ai`) — essas devem ser sempre ignoradas

Para listar as stacks disponíveis:
```bash
ls -d /Users/pablosilva/workshop/dvn-workshop-maio/*/
```

## Argumentos

- **Com argumento** (ex: `terraform-destroy 01-networking-stack-ai`): faz o destroy apenas da stack especificada
- **Sem argumento**: descobre automaticamente todas as stacks (exceto remote-backend) e faz o destroy de cada uma em sequência

## Pipeline de destroy por stack

Execute os passos abaixo para cada stack, sempre na ordem indicada. Se qualquer passo falhar, pare e reporte o erro antes de continuar.

### Passo 1 — fmt
```bash
cd <caminho-da-stack>
terraform fmt
```
Se arquivos foram reformatados, liste-os. Não é um erro — apenas registre.

### Passo 2 — validate
```bash
terraform validate
```
Se falhar, exiba a mensagem de erro completa e **não prossiga** para os próximos passos desta stack.

### Passo 3 — plan destroy
```bash
terraform plan -destroy -var-file="envs/production.tfvars"
```
Exiba o output completo do plan para o usuário antes de continuar. Se não houver arquivo `envs/production.tfvars`, rode sem `-var-file`.

### Passo 4 — destroy
```bash
terraform destroy -auto-approve -var-file="envs/production.tfvars"
```
Se não houver arquivo `envs/production.tfvars`, rode sem `-var-file`.

## Output esperado

Para cada stack, apresente um bloco de status claro:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Stack: 01-networking-stack-ai
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✓ fmt      — OK
✓ validate — Success
✓ plan     — 0 to add, 0 to change, 12 to destroy
✓ destroy  — Destroy complete! Resources: 12 destroyed
```

Se houver erro em qualquer passo, marque com `✗` e exiba a mensagem de erro.

## Múltiplas stacks

Quando destruindo todas as stacks, faça uma de cada vez (não em paralelo) para evitar conflitos de state. Ao final, exiba um resumo geral de todas as stacks.

## Observação de segurança

Esse fluxo presume que o usuário realmente deseja destruir a infraestrutura. Se a solicitação estiver ambígua, confirme antes de executar.