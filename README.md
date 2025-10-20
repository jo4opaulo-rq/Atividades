# 🏥 Sistema de Gerenciamento de Consultas Médicas

## 📘 Descrição Geral
Este projeto implementa um sistema básico de **gerenciamento de consultas médicas**, permitindo o cadastro e a listagem de **médicos**, **pacientes** e **consultas**.  
O sistema foi desenvolvido em **Java**, utilizando orientação a objetos e princípios de encapsulamento e herança.

---

## 🧩 Estrutura do Projeto

```
├── Consulta.java
├── Gerenciador.java
├── Main.java
├── Medico.java
├── Paciente.java
└── Pessoa.java
```

### **Pessoa.java**
Classe base que representa uma pessoa genérica.  
Contém atributos comuns, como:
- `nome`
- `cpf`
- `telefone`

Métodos principais:
- Construtor com inicialização dos dados básicos.
- Getters e setters.
- `toString()` sobrescrito para exibir informações formatadas.

---

### **Medico.java**
Classe que herda de `Pessoa`.  
Adiciona informações específicas de médicos, como:
- `crm`
- `especialidade`

Métodos principais:
- Construtor estendendo `Pessoa`.
- Getters e setters específicos.
- Sobrescrita de `toString()` para exibir nome, CRM e especialidade.

---

### **Paciente.java**
Classe que também herda de `Pessoa`.  
Adiciona atributos específicos de pacientes:
- `idade`
- `sexo`
- `endereco`

Métodos principais:
- Construtor completo.
- Getters e setters.
- `toString()` detalhando os dados do paciente.

---

### **Consulta.java**
Representa uma **consulta médica**.  
Relaciona um **paciente** e um **médico**, com informações sobre:
- `data`
- `hora`
- `motivo`

Métodos principais:
- Construtor com todos os atributos.
- Getters e setters.
- `toString()` com resumo da consulta.

---

### **Gerenciador.java**
Classe responsável pela **gestão das listas** de médicos, pacientes e consultas.  
Fornece métodos para:
- Cadastrar médicos e pacientes.
- Agendar consultas.
- Listar todos os registros.

Internamente, utiliza listas (`ArrayList`) para armazenar os objetos.

---

### **Main.java**
Classe principal do sistema.  
Responsável por:
- Exibir o menu interativo no console.
- Receber entradas do usuário (via `Scanner`).
- Invocar métodos do `Gerenciador`.

Funcionalidades disponíveis:
1. Cadastrar médico  
2. Cadastrar paciente  
3. Agendar consulta  
4. Listar médicos  
5. Listar pacientes  
6. Listar consultas  
7. Encerrar o programa

---

## ⚙️ Requisitos
- **Java 11** ou superior.
- Nenhuma dependência externa além da biblioteca padrão do Java.

---

## 🚀 Execução
Para compilar e executar o projeto:

```bash
javac *.java
java Main
```

O menu principal será exibido no terminal para interação.

---

## 📈 Possíveis Extensões Futuras
- Persistência de dados em arquivo ou banco de dados.  
- Interface gráfica com JavaFX ou Swing.  
- Validação de entradas e controle de erros aprimorados.  
- Funcionalidade de busca e cancelamento de consultas.
