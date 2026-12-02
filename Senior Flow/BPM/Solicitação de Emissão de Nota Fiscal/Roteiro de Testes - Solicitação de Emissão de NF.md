# Roteiro de Testes – Solicitação de Emissão de NF
Marque cada caso: ✅ ok · ❌ falhou (anote o que viu).

## 0. Antes de começar

- Importar o ZIP v59. Em Conflitos: Formulário = **Criar nova versão**; Entidade, Plugins e Fontes = **Sobrescrever**.
- Hoje todas as tarefas vão para o **próprio solicitante**, então dá para testar o fluxo inteiro com um usuário só.
- Separe: 1 cliente cadastrado no ERP, 1 CPF/CNPJ **não** cadastrado, 1 produto, 1 serviço e 1 arquivo PDF.

---

## 1. Solicitação (formulário)

| # | Como testar | Resultado esperado |
|---|---|---|
| 1.1 | Abrir nova solicitação | Data, Solicitante e Área já preenchidos. Seções 5 e 6 (validação, pedido, nota) **sem campos** visíveis |
| 1.2 | Clicar Enviar com tudo vazio | Bloqueia e aponta os obrigatórios |
| 1.3 | Selecionar Empresa | Código e nome da empresa preenchidos |
| 1.4 | Abrir Filial | Lista **só** as filiais da empresa escolhida |
| 1.5 | Abrir Operação para Faturamento | Lista transações da empresa; Descrição da Transação preenche sozinha |
| 1.6 | Competência | Aceita mês/ano (mm/aaaa) |
| 1.7 | Urgente = Sim | Motivo da Urgência aparece e fica obrigatório |
| 1.8 | Enviar sem anexo | Bloqueia |
| 1.9 | Cliente já Cadastrado = Sim | Cliente obrigatório; ao escolher, preenche código e CPF/CNPJ |
| 1.10 | Cliente já Cadastrado = Não | Combo Cliente bloqueado; CPF/CNPJ e "Dados do Cliente para Cadastro" obrigatórios |
| 1.11 | Destinatário é o Tomador = Sim | Campos do destinatário ficam ocultos (contatos continuam) |
| 1.12 | Tomador = Não → Destinatário já Cadastrado = Sim → escolher destinatário | Razão social, CPF/CNPJ, endereço, cidade, UF e CEP preenchidos |
| 1.13 | Tomador = Não → Já Cadastrado = Não | Campos do destinatário liberados para digitação e obrigatórios |
| 1.14 | Dados cadastrais confirmados = Não | Divergência cadastral aparece e fica obrigatória |
| 1.15 | Item: Tipo = Produto | Mostra Produto e descrição; esconde Serviço |
| 1.16 | Item: Tipo = Serviço | Mostra Serviço e descrição; esconde Produto |
| 1.17 | Quantidade ou Valor Unitário = 0 | Mensagem "deve ser maior que zero" |
| 1.18 | Quantidade 2 × Valor 10 | Valor Total = 20 |
| 1.19 | Possui Distribuição Interna = Sim / Não | Sim: grade de distribuição; Não: Centro de Custo |
| 1.20 | Recebimento identificado, Pagador diferente, Venda de bem, Remessa, Débito/Crédito = Sim | Abre e exige os campos de cada bloco |

## 2. Encaminhamento automático (ao enviar)

| # | Situação na solicitação | Encaminhamento | Vai para |
|---|---|---|---|
| 2.1 | Cliente cadastrado, dados confirmados, Tomador = Sim | 2 | **Validação** |
| 2.2 | Cliente já Cadastrado = Não | 1 | **Cadastro Cliente** |
| 2.3 | Dados cadastrais confirmados = Não | 1 | **Cadastro Cliente** |
| 2.4 | Tomador = Não e Destinatário já Cadastrado = Não | 1 | **Cadastro Cliente** |
| 2.5 | Tomador = Não e Destinatário já Cadastrado = Sim | 2 | **Validação** |

Não aparece botão de escolha: o fluxo decide sozinho.

## 3. Cadastro Cliente

| # | Como testar | Resultado esperado |
|---|---|---|
| 3.1 | Abrir a tarefa | Dados da solicitação só leitura; editáveis só Cadastro Regularizado e Observação |
| 3.2 | Concluir sem preencher | Bloqueia (os dois são obrigatórios) |
| 3.3 | Concluir um caso vindo do 2.2 | Volta para o **Solicitante (Ajuste)** selecionar o cliente |
| 3.4 | Concluir um caso vindo da Validação (botão "Pendência de cadastro") | Volta para a **Validação** |

## 4. Ajuste (solicitante)

| # | Como testar | Resultado esperado |
|---|---|---|
| 4.1 | Abrir um Ajuste | Formulário editável; checklist e observações de quem devolveu visíveis só leitura |
| 4.2 | Corrigir e Reenviar | Passa de novo pelo encaminhamento automático (seção 2) |

## 5. Validação (Faturamento)

| # | Como testar | Resultado esperado |
|---|---|---|
| 5.1 | Abrir a tarefa | Solicitação só leitura. Editáveis: 6 itens do checklist, Observação e Status |
| 5.2 | Concluir sem o checklist | Bloqueia: os 6 itens são obrigatórios |
| 5.3 | Algum item "Não conforme" | Observação da Validação fica obrigatória |
| 5.4 | Duplicidade = Possível duplicidade | Observação obrigatória |
| 5.5 | Análise fiscal = Sim (qualquer motivo) | Observação obrigatória |
| 5.6 | Botão **Completo** | Vai para **Aprovação** |
| 5.7 | Botão **Possível duplicidade** | Vai para **Tratar Duplicidade** |
| 5.8 | Botão **Pendência de cadastro** | Vai para **Cadastro Cliente** e depois volta à Validação (3.4) |
| 5.9 | Botão **Solicitar análise fiscal** | Vai para **Análise Fiscal** |
| 5.10 | Botão **Devolver para ajuste** | Vai para o **Solicitante (Ajuste)** |
| 5.11 | Botão **Cancelar** | Processo encerra em **Cancelado** |

## 6. Tratar Duplicidade

| # | Como testar | Resultado esperado |
|---|---|---|
| 6.1 | Concluir sem justificativa | Bloqueia |
| 6.2 | **Prosseguir justificado** | Vai para **Aprovação** |
| 6.3 | **Cancelar** | Encerra em **Cancelado** |

## 7. Análise Fiscal

| # | Como testar | Resultado esperado |
|---|---|---|
| 7.1 | Abrir a tarefa | Mostra o motivo marcado na Validação (Análise fiscal necessária) |
| 7.2 | Concluir sem Resultado ou Parecer | Bloqueia |
| 7.3 | **Liberar** | Volta para **Validação** |
| 7.4 | **Devolver para ajuste** | Vai para o **Solicitante (Ajuste)** |
| 7.5 | **Impedir a operação** | Encerra em **Cancelado** |

## 8. Aprovação

| # | Como testar | Resultado esperado |
|---|---|---|
| 8.1 | **Aprovar** | Vai para **Gerar pedido de venda** |
| 8.2 | **Solicitar ajuste** | Vai para o **Solicitante (Ajuste)** |
| 8.3 | **Cancelar** | Encerra em **Cancelado** |

## 9. Gerar pedido de venda

| # | Como testar | Resultado esperado |
|---|---|---|
| 9.1 | Informar nº do pedido → **Pedido gerado** | Vai para **Faturamento** |
| 9.2 | **Erro de integração** | Fica em Gerar pedido de venda para nova tentativa |
| 9.3 | **Cancelar** | Encerra em **Cancelado** |

## 10. Faturamento

| # | Como testar | Resultado esperado |
|---|---|---|
| 10.1 | Concluir sem Nº da Nota ou Data de Emissão | Bloqueia |
| 10.2 | Preencher e **Nota emitida** | Vai para **Entrega NF** |

## 11. Entrega NF

| # | Como testar | Resultado esperado |
|---|---|---|
| 11.1 | Concluir sem Data de Entrega, Enviado ao Cliente ou anexo da NF | Bloqueia |
| 11.2 | Preencher e **Encerrar** | Processo **finalizado** |

## 12. Visibilidade (em todas as etapas)

| # | Como testar | Resultado esperado |
|---|---|---|
| 12.1 | Abrir cada tarefa | Só os campos da própria etapa editáveis; os anteriores só leitura; os das etapas futuras ocultos |

---

## Fora do escopo desta versão (não reportar como erro)

- Duplicidade **automática** (hoje o Faturamento verifica e marca).
- Ordem de Venda **automática** no ERP (hoje o número é informado manualmente).
- Status atualizado sozinho, SLA, lembretes e cancelamento por inatividade.
- Responsáveis reais por etapa (hoje tudo vai para o solicitante).
- Produto e serviço listam todos os itens, sem filtro por empresa.
- Ao trocar a empresa, filial e operação não são limpas automaticamente.
