# NutriSoft

Aplicação desktop acadêmica para cálculos e estimativas nutricionais.

Desenvolvido durante o curso técnico em Desenvolvimento de Sistemas.

## Funcionalidades

- Cálculo de índice de massa corporal (IMC) e classificação.
- Estimativa de gasto calórico com fator de atividade.
- Distribuição de macronutrientes (50% carboidratos, 25% proteínas, 25% gorduras).
- Validação de entradas numéricas e campos obrigatórios.

## Arquitetura

- `TelaInicial.java`: navegação entre módulos.
- `TelaIMC.java`: cálculo de IMC.
- `TelaGastoCalorico.java`: estimativa de gasto energético.
- `TelaRecomendacoes.java`: cálculo de macronutrientes.

**Limitações:** projeto educacional, com estimativas simplificadas. Não substitui avaliação profissional individualizada.

## Tecnologias

Java 21, Java Swing, Apache Ant e Apache NetBeans. Não há dependências Java externas declaradas.

## Como executar

### Pelo NetBeans

1. Instale o JDK 21 (ou versão compatível) e o Apache NetBeans com suporte a projetos Java/Ant.
2. Abra a pasta do projeto em **File > Open Project**.
3. Selecione o JDK 21 nas propriedades, se necessário.
4. Execute o projeto com **Run Project (F6)**.

### Pelo terminal

Com JDK 21 e Apache Ant instalados, execute na raiz:

```bash
ant clean jar
java -jar dist/NutriSoft.jar
```

## Autoria

Ilda Ester — [esterstx](https://github.com/esterstx).
