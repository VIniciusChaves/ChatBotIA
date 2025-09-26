# Café Raro Bot (Chatbot de E-commerce de Cafés Especiais)

Este projeto implementa um **chatbot simulador de atendimento** para um e-commerce fictício de cafés especiais chamado **Café Raro**. O chatbot auxilia o cliente a escolher cafés de acordo com preferências, apresenta os preços e sugere produtos disponíveis.

---

## Funcionalidades

* Atendimento interativo, seguindo um roteiro predefinido.
* Capacidade de refinar escolhas do cliente com perguntas sobre sabor, tipo e intensidade do café.
* Simulação de busca de preços em um catálogo fictício de cafés.
* Apresentação organizada dos preços e informações das lojas.
* Permite o usuário fazer múltiplas consultas.
* Comando de saída: digite `sair` para encerrar o atendimento.

---

## Tecnologias Utilizadas

* **Python 3.10+**
* Biblioteca [Google Generative AI](https://pypi.org/project/google-generativeai/)
* JSON para armazenamento do catálogo fictício
* Expressões regulares (`re`) para extrair comandos

---

## Estrutura do Código

* `roteiro_cafe_raro`: Define o roteiro e o comportamento do chatbot.
* `buscar_precos_api_simulada(nome_cafe)`: Função que simula uma API de busca de preços e retorna os dados em JSON.
* `iniciar_atendimento()`: Função principal que inicia o chatbot, recebe perguntas do usuário e processa as respostas.
* O chatbot utiliza o modelo **`gemini-2.0-flash`** do Google Generative AI para gerar respostas simuladas.

---

## Como Executar

1. **Instalar Python** (3.10 ou superior recomendado)
2. **Instalar dependências**:

```bash
pip install google-generativeai
```

3. **Configurar sua API Key do Google Generative AI**:

```python
GOOGLE_GEMINI_API_KEY = 'SUA_CHAVE_AQUI'
```

4. **Executar o chatbot**:

```bash
python seu_arquivo_chatbot.py
```

5. **Uso do chatbot**:

* Digite suas perguntas sobre cafés, como:

  * “Quero um café doce”
  * “Preciso de um blend forte”
  * “Sombra da Montanha”
* Para encerrar, digite:

```text
sair
```

---

## Exemplo de Interação

```text
Iniciando atendimento do Café Raro Bot (Modo API Simulada)...

> Café Raro Bot: Olá! Eu sou o Assistente Café Raro. Qual tipo de café você procura hoje?

> Você: Quero um café doce

> Café Raro Bot: Você prefere um café com notas cítricas ou mais achocolatado?

> Você: Achocolatado

> Café Raro Bot: [PESQUISAR_PRECOS_PARA: "Doçura do Vale"]

> Café Raro Bot: Aqui estão os preços encontrados:
- Loja: Café Raro Shop | Modelo: Doçura do Vale 250g | Preço: R$ 58,00
- Loja: Grãos Premium | Modelo: Doçura do Vale 250g | Preço: R$ 60,00

Deseja conhecer outro café?
```

---

## Observações

* Este chatbot funciona **em modo simulado**, sem conexão com lojas reais.
* Para utilizar a integração real com **Google Generative AI**, é necessário possuir uma **API Key válida**.
* O catálogo de cafés e preços pode ser facilmente expandido no dicionário `banco_de_dados_falso`.

---

## Autor

* Vinicius Chaves

---

## Licença

Este projeto é fornecido **sem garantia** e pode ser usado para fins educativos e de estudo.
