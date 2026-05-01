## # > **1. Story Board - Protótipo (Sequencia de Telas)**

-Disponibilização ao link de acesso para visualização dentro do Figma referente ao fluxo principal ( Caminho Feliz ), detalhando o passo a passo do assinante ate a geração do protocolo de pedido.
<img width="1814" height="251" alt="image" src="https://github.com/user-attachments/assets/466109d9-ee26-4118-9ef7-3f245a387717" />


* https://www.figma.com/slides/qtAUBwAdgLLBmog2bwdSwN/ApresenteFrutasEmCasa?node-id=1-42&t=4pnzTG5cifyrTn0l-0 (**Link Slides FIGMA**)
* https://www.youtube.com/watch?v=L4XybSpkIOw (**Link video apresentação.**)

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
| **Produto** | Nome, tipo (Fruta, Legume ou verdura) e categoria. | Representação dos itens e suas unidades. |
| **Cesta** | Lista de Produtos selecionados e status | Armazenar os produtos escolhidos e validar o processo da compra. |
| **ItemCesta** | Quantidade, Subtotal | Ligar um produto especifico a uma cesta com a sua quantidade |
| **Endereço** | Logadouro, Número, CEP, Cidade | Armazenar e validar os locais de entrega do assinante |
| **Pagamento** | Inserir dados do cartão e número do protocolo. | Validar a operação junto a operadora do cartão e gera protocolo para rastreio. |
| **Cartão de Credito** | Inserir dados do cartão. | Armazenar o meio de pagamento para futuras cobranças da assinatura. |
| **Protocolo** | CodigoGerado, DataEmissão. | Após validação de pagamento gera numero de protocolo mostrando o final da operação. |

***

**3. Diagrama de classe de Domínio (Entrega 2)**

<img width="1217" height="718" alt="image" src="https://github.com/user-attachments/assets/8f3df76f-07d5-4663-a832-98696e4d166c" />


***


**4. Diagrama de Sequencia (Entrega 3)**

<img width="1093" height="649" alt="image" src="https://github.com/user-attachments/assets/2239b096-475f-4613-b9a9-efec4105f6e9" />


***

**Diagrama de classe de Projeto**

<img width="1028" height="687" alt="image" src="https://github.com/user-attachments/assets/482946e8-57fd-4d47-9571-f37c4a7153be" />

