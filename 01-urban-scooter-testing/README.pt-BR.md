# Urban Scooter — Testes Web e de API

**Idiomas:** [Español](README.md) | [Português](README.pt-BR.md)

Projeto prático de QA realizado durante a minha formação como Analista de QA na TripleTen.

## 🎯 Objetivo do projeto

Validar o formulário de pedido da aplicação web Urban Scooter e verificar os endpoints da API de criação e exclusão de entregadores.

## 🧪 Metodologia

### Testes web
Casos de teste funcionais, positivos e negativos, para o formulário "About Customer" (primeira etapa do pedido).

- **Campos:** nome, sobrenome, endereço, estação de metrô e telefone
- **Técnicas:** classes de equivalência, análise de valores limite, campos obrigatórios, caracteres permitidos e não permitidos
- **Ambiente:** Google Chrome 85 ou superior e Opera 71 ou superior, resolução 1280 × 720

### Testes de API

| Operação | Endpoint | Cenários |
| --- | --- | --- |
| Criar entregador | `POST /api/v1/courier` | Criação correta, login existente, sem login, sem password |
| Excluir entregador | `DELETE /api/v1/courier/:id` | Existente, duas vezes, inexistente, ID vazio, sem ID |

**Códigos HTTP verificados:** 201, 200, 400, 404 e 409

## 📊 Resultado

- **Web:** 49 casos executados no Chrome e no Opera: 43 aprovados e 6 reprovados. Os 6 defeitos foram documentados no Jira.
- **API:** 9 casos executados, 9 aprovados, 0 com falha.

## 🛠️ Ferramentas utilizadas

Jira · Google Chrome · Opera · GitHub

## 📚 O que aprendi

- Criar e executar casos de teste positivos e negativos
- Aplicar classes de equivalência e análise de valores limite
- Identificar e documentar defeitos no Jira
- Validar uma API pelos códigos HTTP

## 🚀 Melhorias possíveis

- Automatizar os 9 casos de API com Python e Pytest
- Adicionar capturas como evidência dos resultados
- Ampliar a cobertura para as próximas etapas do pedido e outros endpoints

## 📁 Como ver o projeto

- [Casos de teste web](web-testing/test-cases.md)
- [Relatórios de bugs](web-testing/bug-reports.md)
- [Casos de teste de API](api-testing/test-cases.md)
- [Checklist de API](api-testing/api-checklist.md)
