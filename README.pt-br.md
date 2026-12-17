🇧🇷 Português | 🇺🇸 [English](README.md)

# 🗄️ SQL e Modelagem Relacional

Este repositório reúne os quatro trabalhos desenvolvidos na disciplina **SQL e Modelagem Relacional**, com foco em projeto de bancos de dados, normalização, manipulação de dados e consultas SQL analíticas.

## 🎯 Objetivo

O objetivo deste repositório é construir uma base sólida em bancos de dados relacionais, aplicando regras de negócio, normalizando dados crus, garantindo integridade referencial e escrevendo consultas SQL confiáveis — do básico ao uso de joins e agregações avançadas.

---

## 📚 Conteúdos Abordados

Ao longo dos quatro trabalhos, foram praticados os seguintes conceitos:

- Fundamentos de bancos de dados relacionais: tabelas, linhas, colunas, entidades e atributos
- Modelagem de dados e cardinalidades (`1:1`, `1:N` e `N:N` com tabelas associativas)
- Restrições e integridade de dados (`PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`, `CHECK`)
- Normalização de dados (**1FN**, **2FN** e **3FN**) e reestruturação de schemas
- Operações DDL e DML (`CREATE`, `ALTER`, `DROP`, `INSERT`, `UPDATE`, `DELETE`)
- Lógica condicional (`CASE`) e filtros dinâmicos com datas (`date()`, `strftime()`)
- Consultas avançadas: `INNER JOIN`, `LEFT JOIN` (anti-join), `SELF-JOIN`, múltiplos aliases e `UNION ALL`
- Depuração de agregações SQL (`WHERE` vs. `HAVING`, `GROUP BY`, `COUNT`)

---

## 📂 Estrutura do Repositório

Cada pasta possui o seu próprio `README.md` com documentação detalhada, cenários de negócio e lista dos arquivos internos:

```text
.
├── assignment-01/
├── assignment-02/
├── assignment-03/
├── assignment-04/
├── .gitignore
├── LICENSE
├── README.md
├── README.pt-br.md
└── requirements.txt
```

| Pasta | Foco |
| :--- | :--- |
| [`assignment-01/`](./assignment-01) | Introdução e Modelagem Básica |
| [`assignment-02/`](./assignment-02) | Normalização de Banco de Dados SQL e Modelagem Relacional |
| [`assignment-03/`](./assignment-03) | Manipulação de Dados SQL e Manutenção de Banco de Dados |
| [`assignment-04/`](./assignment-04) | Consultas SQL Avançadas, Modelagem Relacional e Normalização de Banco de Dados |

---

## 🚀 Status

**Concluído** — Todos os quatro trabalhos da disciplina foram finalizados e documentados.

---

## 🛠️ Tecnologias Utilizadas

- **SQL (SQLite)**
- **Python** (`sqlite3` e `pandas`)
- **Jupyter Notebook**
- **Modelagem de Bancos de Dados Relacionais**

---

## ▶️ Como Executar Localmente

1. Clone o repositório e crie um ambiente virtual:
   ```bash
   python -m venv env
   ```
2. Ative o ambiente virtual e instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Acesse a pasta do trabalho desejado e execute o notebook desde o início.

---

## 📌 Observação

Este repositório tem foco em aprendizado e prática dos fundamentos de bancos de dados relacionais. O ambiente virtual local (`env/`), os arquivos de banco de dados SQLite gerados (`.db`) e os documentos da faculdade estão ignorados via `.gitignore`.
