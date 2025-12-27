    PROCESSADOR E ANÁLISES DE INVOICES E ARQUIVOS PDF´s
< DESAFIO TÉCNICO PROPOSTO PARA AVALIAÇÃO DE CONHECIMENTO >

*FUNÇÕES E OBJETIVOS:
>Leitura e Extração de Dados estruturados;
>Validação de Dados;
>Armazenamento de Dados em Arquivo JSON;

*ARQUITETURA DO PROJETO:
Teste Técnico-QCA/  ->Pasta Raiz
invoices/  ->Armazenamentos de Arquivos PDF´s
ingest/  -> Ingestão de Dados

|_  
        >(__pycache__)
        >models.py  -> modelos pydantic(invoice e  items)
        >pdf_reader.py  -> leitura e scanner dos PDF´s
        >repository.py  ->Armazenamento e Criação do JSON

analytics/


|_  
        >(__pycache__)
        >analytics.py -> Requisitos de Análises Com Panda;
        

database.JSON ->Base de dados local gerada automaticamente;

main.py -> arquivo principal do projeto.

requirements.txt -> dependências do projeto.

README.md -> Documentação.

*TECNOLOGIAS UTILIZADAS:
-Python 3.10+
-Pydantic
-Pandas
-pdfplumber
-JSON
-Ambiente Virtual "VENV"

*FUNCIONALIDADES:
- Ingestão de PDF´s

>Leitura automática de todos os PDFs na pasta "invoices"

Extração de:
Order ID
Customer ID
Data do pedido
Itens (produto, quantidade, preço unitário)

-Validação de Dados

Garantia de integridade usando Pydantic
Bloqueio de dados inválidos (quantidade ou preço ≤ 0)

- Alocagem/persistencia

Armazenamento local em database.json
Prevenção de invoices duplicadas pelo order_id

- Análises Geradas

Média do valor total das faturas
Produto mais vendido
Total gasto por produto
Listagem de produtos e preços

*COMO EXECUTAR O PROGRAMA:

1-CLONAR O REPOSITÓRIO
No Terminal:
            
             git clone https://github.com/victorfreitas1-dev/TESTE_TECNICO-QCA.git

2-CRIAR E ATIVAR AMBIENTE VIRTUAL
no terminal:       
           
            python -m venv venv
            
            venv\Scripts\activate

3- INSTALAR AS DEPEDENCIAS:
no Terminal:

            cd TESTE_TECNICO-QCA
            
            pip install -r requirements.txt

4- EXECUTAR:
no terminal:

            python main.py

------------------------------------------------------------------------------------------------------------------------
>Desenvolvido por: Victor Nascimento De Freitas, Recife-PE, Dezembro de 2025.
