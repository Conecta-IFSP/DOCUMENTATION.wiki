# Dicionário relacional — Informações do sistema

> Padrão do Incremento 1 · Módulo SIS

## Resumo

Detalha as coleções reutilizadas, os agregados de relatório e o efeito de cada operação administrativa.

Sem tabelas novas. Este incremento só opera sobre as tabelas já existentes:

| Tabela        | Operação usada aqui                                               |
| ------------- | ----------------------------------------------------------------- |
| `usuario`     | `COUNT`, `INSERT` (teste), `DELETE` (reset, exceto ADMIN_SISTEMA) |
| `organizacao` | `COUNT`, `INSERT` (teste), `DELETE` (reset)                       |
| `comissao`    | `COUNT`, `INSERT` (teste), `DELETE` (reset)                       |

**Regra de integridade:** o reset nunca remove usuários com `tipo = ADMIN_SISTEMA`, senão o sistema fica sem administrador.


[Voltar para Informações do sistema](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Informa%C3%A7%C3%B5es-do-sistema)
