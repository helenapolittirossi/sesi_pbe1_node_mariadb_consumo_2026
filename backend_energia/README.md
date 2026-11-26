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

## Diagrama de Classes
![Diagrama de Classes](docs/diagrama_classes.png)

## Testes realizados no Insomnia

### Teste 01 — Listar usuários
![Teste 01](docs/teste01_listar_usuarios.png)

### Teste 02 — Cadastrar usuário
![Teste 02](docs/teste02_cadastrar_usuario.png)

### Teste 03 — Login
![Teste 03](docs/teste03_login.png)

### Teste 04 — Listar consumos
![Teste 04](docs/teste04_listar_consumos.png)

### Teste 05 — Cadastrar consumo
![Teste 05](docs/teste05_cadastrar_consumo.png)

### Teste 06 — Atualizar consumo
![Teste 06](docs/teste06_atualizar_consumo.png)

### Teste 07 — Média de consumo
![Teste 07](docs/teste07_media_consumo.png)

### Teste 08 — Excluir consumo
![Teste 08](docs/teste08_excluir_consumo.png)

### Teste 09 — Atualizar usuário
![Teste 09](docs/teste09_atualizar_usuario.png)

### Teste 10 — Excluir usuário
![Teste 10](docs/teste10_excluir_usuario.png)
