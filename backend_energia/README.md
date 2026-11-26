# Backend — Gestão de Consumo de Energia

## Descrição
API desenvolvida para registrar equipamentos e locais, acompanhar o consumo de energia elétrica e identificar possíveis desperdícios.

## Tecnologias utilizadas
- Node.js
- Express
- MariaDB
- MySQL2
- Insomnia

## Como executar
1. Criar o banco de dados executando o arquivo `db/script.sql`.
2. Instalar as dependências:
   ```bash
   npm install
   ```
3. Iniciar o servidor:
   ```bash
   npm start
   ```
4. A API ficará disponível em `http://localhost:3000`.

## Funcionalidades
- Cadastro, consulta, atualização e exclusão de usuários.
- Login de usuários.
- Cadastro, consulta, atualização e exclusão de consumos.
- Consulta da média de consumo de energia em kWh.

## Testes
Os testes foram realizados no Insomnia utilizando os métodos GET, POST, PUT e DELETE.

## Diagrama de Classes
O diagrama de classes está disponível na pasta `docs`.
