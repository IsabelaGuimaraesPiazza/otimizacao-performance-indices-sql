# Otimização de Performance no SQL com Índices e EXPLAIN

Este projeto demonstra na prática como diagnosticar consultas lentas em um banco de dados e acelerar a busca por registros utilizando índices remissivos.

# O Problema de Negócio
Na tabela de cadastro (`CLIENTES_BASE`), o time de atendimento realiza buscas constantes utilizando o CPF do cliente. Sem uma estrutura adequada, o motor do banco de dados é obrigado a ler a tabela inteira linha por linha a cada pesquisa, o que gera lentidão.

UTILIZEI: SQL, EXPLAIN ( para diagnostico de lentidão ) E CREATE INDEX ( para criar uma espécie de 'sumário' ) 

<img width="1024" height="491" alt="image" src="https://github.com/user-attachments/assets/d4d4e09a-5433-435c-86f8-a3478af98a3e" />

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/952de651-efc7-480e-aa85-69c6f3d78b50" />


