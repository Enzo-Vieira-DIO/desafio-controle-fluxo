# Desafio Controle de Fluxo - Java

[![Java](https://img.shields.io/badge/Java-17+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![DIO](https://img.shields.io/badge/DIO-Digital%20Innovation%20One-9933FF?style=for-the-badge)](https://web.dio.me)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> Projeto desenvolvido durante a **Formação Java Developer** da [Digital Innovation One (DIO)](https://web.dio.me/track/formacao-java-developer), módulo **Escopo e Estruturas de Controle**.

---

## 📋 Descrição do Desafio

Implementação de um **pequeno sistema contador** que recebe dois parâmetros inteiros via terminal, valida a entrada e imprime uma sequência de números incrementados — aplicando conceitos de **fluxos condicionais, repetições e excepcionais**.

### Requisitos Funcionais

| Requisito | Descrição |
|-----------|-----------|
| **Entrada** | Dois números inteiros via `Scanner` (terminal) |
| **Validação** | Se `parâmetro 1 > parâmetro 2` → lança exceção customizada |
| **Exceção** | `ParametrosInvalidosException` com mensagem: *"O segundo parâmetro deve ser maior que o primeiro"* |
| **Processamento** | `quantidade = parâmetro2 - parâmetro1` |
| **Saída** | Loop `for` imprimindo: `Imprimindo o número 1`, `Imprimindo o número 2`... até `quantidade` |

---

## 🎯 Conceitos Aplicados (Aulas 59-63)

| Aula | Conceito | Aplicação no Projeto |
|------|----------|---------------------|
| **59** | Análise condicional de candidatos | Validação `if (parametroUm > parametroDois)` |
| **60** | `do-while` + aleatoriedade (`ThreadLocalRandom`) | Lógica de controle de repetição |
| **61** | `for` tradicional vs `for-each` | **`for` tradicional** para impressão indexada 1..N |
| **62** | `do-while` com flag + tentativas máximas | Controle de fluxo com variáveis booleanas |
| **63** | **Projeto final integrador** | **Este desafio completo** |

---

## 📁 Estrutura do Projeto

```text
desafio-controle-fluxo/
├── src/
│   ├── Contador.java                      # Classe principal (main + método contar)
│   └── ParametrosInvalidosException.java  # Exceção customizada (extends Exception)
├── README.md                              # Este arquivo
└── LICENSE                                # Licença MIT
```

---

## ▶️ Como Executar

### Pré-requisitos
- **Java 17+** instalado e configurado no PATH
- Terminal / Prompt de comando

### Passos

```bash
# 1. Clone o repositório
git clone https://github.com/Enzo-Vieira-DIO/desafio-controle-fluxo.git
cd desafio-controle-fluxo

# 2. Compile os arquivos
javac src/*.java -d out

# 3. Execute
java -cp out Contador
```

### Exemplo de Execução

```bash
$ java -cp out Contador
Digite o primeiro parâmetro:
12
Digite o segundo parâmetro:
30
Imprimindo o número 1
Imprimindo o número 2
Imprimindo o número 3
...
Imprimindo o número 18
```

```bash
$ java -cp out Contador
Digite o primeiro parâmetro:
10
Digite o segundo parâmetro:
3
O segundo parâmetro deve ser maior que o primeiro
```

---

## 💻 Código Principal

### `ParametrosInvalidosException.java`
```java
public class ParametrosInvalidosException extends Exception {

    public ParametrosInvalidosException(String message) {
        super(message);
    }
}
```

### `Contador.java`
```java
import java.util.Scanner;

public class Contador {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.println("Digite o primeiro parâmetro:");
        int parametroUm = scanner.nextInt();

        System.out.println("Digite o segundo parâmetro:");
        int parametroDois = scanner.nextInt();

        try {
            contar(parametroUm, parametroDois);
        } catch (ParametrosInvalidosException e) {
            System.out.println(e.getMessage());
        } finally {
            scanner.close();
        }
    }

    static void contar(int parametroUm, int parametroDois) throws ParametrosInvalidosException {
        if (parametroUm > parametroDois) {
            throw new ParametrosInvalidosException(
                "O segundo parâmetro deve ser maior que o primeiro"
            );
        }

        int quantidade = parametroDois - parametroUm;

        for (int i = 1; i <= quantidade; i++) {
            System.out.println("Imprimindo o número " + i);
        }
    }
}
```

---

## 🧪 Casos de Teste

| Cenário | Entrada | Saída Esperada |
|---------|---------|----------------|
| **Normal** | `3 10` | Imprime números 1 a 7 |
| **Limite (iguais)** | `5 5` | Nada impresso (quantidade = 0) |
| **Exceção** | `10 3` | `ParametrosInvalidosException: O segundo parâmetro deve ser maior que o primeiro` |
| **Negativos** | `-5 5` | Imprime números 1 a 10 |

---

## 📚 Referências

- **Curso Base**: [Formação Java Developer - DIO](https://web.dio.me/track/formacao-java-developer)
- **Repositório Oficial DIO**: [trilha-java-basico/desafios/controle-fluxo](https://github.com/digitalinnovationone/trilha-java-basico/tree/main/desafios/controle-fluxo)
- **Apresentação das Aulas**: [Google Slides](https://docs.google.com/presentation/d/1kt8Qcrkcv0S0aph4vNcDHeo8G2ek6uyQ/edit?usp=sharing)

---

## 👨‍💻 Autor

**Enzo Vieira**  
Estudante de Análise e Desenvolvimento de Sistemas (5º semestre) | São Paulo, Brasil

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/enzovieira3012/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Enzo-Vieira-DIO)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:enzovieira.trabalho@outlook.com)

---

## 📄 Licença

Este projeto está licenciado sob a **Licença MIT** - veja o arquivo [LICENSE](LICENSE) para detalhes.

---

> *"O trabalho é a realização do possível."* — Maira Kalman