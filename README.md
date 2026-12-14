# CRM de Leads

Projeto pessoal de estudos: um CRM simples para gerenciar leads, construído para aprender **Python, Flask e SQL** na prática.

> 🚧 **Status: pausado.** Comecei este projeto enquanto aprendia SQL e pausei para fortalecer a base em Python e Java. A estrutura já existe e a intenção é retomar — o plano está no fim deste README.

## O que já existe

- **Flask** rodando com as primeiras rotas (`/` e `/sobre`) em `app.py`
- **Modelo de dados** em `crm/models.py`
- **Camada de banco de dados** em `crm/database.py`
- **Testes** em `tests/` (`test_models.py` e `test_database.py`)

## Estrutura

```
crm-leads/
├── app.py              # aplicação Flask e rotas
├── crm/
│   ├── models.py       # modelo de dados dos leads
│   └── database.py     # acesso ao banco de dados
├── tests/              # testes automatizados
└── requirements.txt
```

## Como rodar

```bash
pip install -r requirements.txt
python app.py
```

## Plano de retomada

- [ ] Revisar o modelo de dados e o banco
- [ ] CRUD completo de leads (criar, listar, editar, excluir)
- [ ] Interface web simples para gerenciar os leads
- [ ] Busca e filtro por status do lead

---

Projeto de estudo de [João Felipe (Nix)](https://github.com/joao-nix) — Sistemas de Informação, desenvolvedor em formação.
