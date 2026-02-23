# Voll.med API 🩺

API REST desenvolvida em Java e Spring Boot para o gerenciamento de uma clínica médica. O projeto inclui funcionalidades de cadastro de médicos e pacientes, agendamento de consultas e autenticação segura via JWT.

## 🚀 Tecnologias Utilizadas
* **Java 21**
* **Spring Boot 4.0.1**
* **Maven**
* **MySQL**
* **Hibernate/JPA**
* **Spring Security & JWT**
* **Flyway** (Migrações de banco de dados)

## 🛠️ Configuração e Instalação

### 1. Pré-requisitos
* JDK 21 instalado.
* MySQL instalado e rodando.
* Criar o banco de dados: `CREATE DATABASE vollmed_api;`.

### 2. Segurança e Variáveis de Ambiente
Por questões de segurança, as informações sensíveis não estão no código. Você deve configurar as seguintes variáveis no seu ambiente ou IDE:

| Variável | Descrição | Exemplo |
| :--- | :--- | :--- |
| `DATASOURCE_URL` | URL de conexão JDBC | `jdbc:mysql://localhost:3306/vollmed_api` |
| `DATASOURCE_USERNAME` | Seu usuário do banco | `root` |
| `DATASOURCE_PASSWORD` | Sua senha do banco | `sua_senha` |
| `JWT_SECRET` | Senha para assinatura de tokens | `chave_secreta_aqui` |

### 3. Como rodar
```bash
# Na raiz do projeto
./mvnw spring-boot:run

🧪 Rodando os Testes
Para executar os testes automatizados da aplicação (Unitários e de Integração), utilize o comando:
./mvnw test

📦 Gerando o arquivo executável (Build)
Para gerar o arquivo .jar da aplicação, execute:
./mvnw clean package
