## # > **1. Story Board - Protótipo (Sequencia de Telas)**

-Disponibilização ao link de acesso para visualização dentro do Figma referente ao fluxo principal ( Caminho Feliz ), detalhando o passo a passo do assinante ate a geração do protocolo de pedido.

https://www.figma.com/design/mEtJpuuZledOnmzxlA5M3N/ApresenteFrutasEmCasa?node-id=0-1&p=f&t=3H4U8og7QHL0KQtZ-0

**Sequencia de telas Identificadas*
1. **Apresentação e validação**: Informa o celular e envia o SMS
2. **Planos:** O assinante terá que escolher um dos planos para assinar.
3. **Montagem da Cesta de Frutas:** Escolher conforme limite do plano.
4. **Montagem da cesta de Legumes:** Escolher conforme limite do plano.
5. **Montagem da cesta de Verduras:** Escolher conforme limite do plano.
6. **Resumo e Endereço:** Resumo da Cesta e dados para entrega.
7. **Pagamento:** Inserir os dados de cartão de credito.
8. **Confirmação:** Exibir a mensagem de sucesso/boas vindas junto com protocolo.

***


**2. Lista de Classes Candidatas identificadas.**
| Classe | Atributos | Responsabilidades |
| :--- | :--- | :--- |
| **Assinante** | Celular e Endereço | Identificar o cliente e definir a CEP/localização da entrega. |
| **Plano** | Nome e número de itens | Define a quantidade de acessos a itens pelo usuário de acordo com o plano escolhido. |
| **Produto** | Nome, tipo (Fruta, Legume ou verdura) e unidades. | Representação dos itens e suas unidades. |
| **Cesta** | Lista de Produtos selecionados e status | Armazenar os produtos escolhidos e validar o processo da compra. |
| **Pagamento** | Inserir dados do cartão e número do protocolo. | Validar a operação junto a operadora do cartão e gera protocolo para rastreio. |

***
