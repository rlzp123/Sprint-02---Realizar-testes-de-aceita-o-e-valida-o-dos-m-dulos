# Plano de testes de aceitação e validação
## Industrial Control Tower — Sprint 2

## 1. Objetivo

Este documento organiza os testes previstos para verificar se os módulos desenvolvidos na Sprint 2 atendem ao comportamento esperado. A validação considera autenticação, controle de acesso, navegação, APIs e os módulos de pedidos, materiais e estoque.

Os testes devem ser executados no ambiente da aplicação. Os resultados precisam ser preenchidos pela equipe após cada execução.

## 2. Critérios de registro

Para cada teste, registrar:
- **Resultado:** Aprovado, Reprovado ou Não executado.
- **Evidência:** captura de tela, resposta da API ou registro que comprove o resultado.
- **Observação:** erro encontrado ou informação relevante.

> Os casos abaixo representam o planejamento dos testes. Eles não indicam que a execução já foi realizada.

## 3. Casos de teste

### 3.1 Autenticação de usuários

| ID | Cenário | Procedimento | Resultado esperado | Resultado |
|---|---|---|---|---|
| AUT-01 | Login com dados válidos | Informar credenciais cadastradas e entrar. | O usuário deve conseguir acessar a área autenticada. | Não executado |
| AUT-02 | Login com senha incorreta | Informar um usuário válido e uma senha incorreta. | O acesso deve ser negado e uma mensagem adequada deve ser exibida. | Não executado |
| AUT-03 | Campos obrigatórios | Tentar entrar sem preencher os campos necessários. | O sistema deve solicitar o preenchimento dos campos. | Não executado |
| AUT-04 | Encerrar sessão | Sair da conta após autenticar. | A sessão deve ser encerrada e as áreas protegidas não devem permanecer acessíveis. | Não executado |

### 3.2 Controle de acesso

| ID | Cenário | Procedimento | Resultado esperado | Resultado |
|---|---|---|---|---|
| ACE-01 | Acesso sem autenticação | Tentar abrir diretamente uma página protegida. | O sistema deve impedir o acesso ou direcionar para o login. | Não executado |
| ACE-02 | Acesso conforme perfil | Entrar com usuários de perfis diferentes, caso existam. | Cada usuário deve visualizar somente as funções permitidas ao seu perfil. | Não executado |
| ACE-03 | Acesso após sair | Encerrar a sessão e tentar retornar a uma página protegida. | O conteúdo protegido não deve ser exibido sem nova autenticação. | Não executado |

### 3.3 Navegação

| ID | Cenário | Procedimento | Resultado esperado | Resultado |
|---|---|---|---|---|
| NAV-01 | Menus principais | Acessar cada opção do menu. | Cada opção deve abrir a página ou seção correspondente. | Não executado |
| NAV-02 | Navegação entre módulos | Alternar entre pedidos, materiais e estoque. | As páginas devem abrir sem erros e manter a navegação consistente. | Não executado |
| NAV-03 | Atualização da página | Atualizar o navegador em uma página do sistema. | A aplicação deve responder adequadamente, respeitando a autenticação e a rota acessada. | Não executado |

### 3.4 APIs

| ID | Cenário | Procedimento | Resultado esperado | Resultado |
|---|---|---|---|---|
| API-01 | Consultar registros | Enviar uma requisição de consulta ao endpoint disponível. | A API deve retornar os registros no formato esperado. | Não executado |
| API-02 | Cadastrar registro válido | Enviar dados válidos para um endpoint de cadastro. | O registro deve ser criado e a resposta deve indicar sucesso. | Não executado |
| API-03 | Enviar dados inválidos | Enviar campos obrigatórios ausentes ou valores inválidos. | A API deve rejeitar os dados e retornar uma resposta de erro adequada. | Não executado |
| API-04 | Atualizar registro | Alterar um registro existente usando o endpoint correspondente. | Os dados devem ser atualizados corretamente. | Não executado |
| API-05 | Excluir registro | Solicitar a exclusão de um registro de teste. | A API deve executar a operação conforme as regras do sistema e confirmar o resultado. | Não executado |

### 3.5 Módulo de pedidos

| ID | Cenário | Procedimento | Resultado esperado | Resultado |
|---|---|---|---|---|
| PED-01 | Cadastrar pedido | Preencher os campos necessários com dados válidos. | O pedido deve ser salvo e aparecer na consulta. | Não executado |
| PED-02 | Consultar pedidos | Abrir a listagem de pedidos. | Os pedidos cadastrados devem ser apresentados corretamente. | Não executado |
| PED-03 | Validar campos | Tentar salvar um pedido sem informações obrigatórias. | O sistema deve impedir o cadastro incompleto e indicar os campos necessários. | Não executado |
| PED-04 | Atualizar pedido | Alterar informações de um pedido existente. | A alteração deve ser salva e exibida na consulta. | Não executado |

### 3.6 Módulo de materiais e estoque

| ID | Cenário | Procedimento | Resultado esperado | Resultado |
|---|---|---|---|---|
| EST-01 | Cadastrar material | Informar os dados de um material válido. | O material deve ser salvo e aparecer na listagem. | Não executado |
| EST-02 | Consultar estoque | Acessar a consulta de materiais e quantidades. | Os dados e saldos devem ser apresentados corretamente. | Não executado |
| EST-03 | Atualizar quantidade | Registrar uma movimentação ou alteração prevista pelo sistema. | A quantidade deve ser atualizada conforme a operação realizada. | Não executado |
| EST-04 | Validar quantidade | Informar valor inválido, como quantidade negativa, quando não permitida. | O sistema deve impedir a operação e apresentar uma mensagem adequada. | Não executado |
| EST-05 | Verificar persistência | Atualizar a página e consultar novamente o material. | Os dados salvos devem continuar disponíveis. | Não executado |

## 4. Resumo da execução

Preencher esta tabela depois de executar os casos de teste.

| Módulo | Total de testes | Aprovados | Reprovados | Não executados |
|---|---:|---:|---:|---:|
| Autenticação | 4 | — | — | 4 |
| Controle de acesso | 3 | — | — | 3 |
| Navegação | 3 | — | — | 3 |
| APIs | 5 | — | — | 5 |
| Pedidos | 4 | — | — | 4 |
| Materiais e estoque | 5 | — | — | 5 |
| **Total** | **24** | **—** | **—** | **24** |

## 5. Registro de problemas encontrados

| Data | ID do teste | Problema identificado | Ação necessária | Situação |
|---|---|---|---|---|
| — | — | Nenhum problema registrado até o momento. | Atualizar após a execução dos testes. | Pendente |

## 6. Critérios de aceitação

Um módulo poderá ser considerado validado quando:
- Os principais fluxos previstos puderem ser concluídos.
- Os dados forem registrados e apresentados corretamente.
- Entradas inválidas forem tratadas adequadamente.
- O acesso às funcionalidades respeitar a autenticação e as permissões definidas.
- Não houver falhas que impeçam o uso das funcionalidades testadas.

Falhas encontradas devem ser registradas, corrigidas e testadas novamente antes da aprovação do módulo.

## 7. Considerações finais

Este plano serve como roteiro para a validação dos módulos da Sprint 2. Após a execução, a equipe deverá atualizar os resultados, anexar as evidências e registrar os problemas encontrados. Assim será possível acompanhar o que foi aprovado e o que ainda precisa de ajustes.

---

**Projeto:** Industrial Control Tower  
**Atividade:** Realizar testes de aceitação e validação dos módulos  
**Sprint:** 2
