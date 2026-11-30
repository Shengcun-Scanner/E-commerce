# Módulo `order`

## Responsabilidade

Representa pedidos e seus itens, incluindo ciclo de vida do pedido e estados individuais dos itens. O carrinho pertence ao módulo `cart`.

## Estrutura e arquitetura

- `application/service/`: serviço de identidade usado nos fluxos do pedido.
- `application/usecase/order/`: consultas e confirmação de entrega; `contract/` define suas portas e `dto/` os modelos de listagem.
- `application/usecase/item/`: operações/transições de estado de item; `contract/` contém as interfaces correspondentes.
- `domain/`: `Order`, `OrderItem`, IDs, exceções e `OrderRepository`.
- `domain/state/order/`: estados e status do pedido; `domain/state/itens/`: estados e status do item.
- `infra/config/`, `controller/`, `gateway/`, `mapper/`, `persistencia/`: composição, HTTP, adaptação JPA, conversão e entidades persistidas. A grafia `persistencia` é a do pacote existente.

## Casos de uso encontrados

- Listar pedidos do cliente: `ListOrdersImpl`, exposto por `GET /customer/orders` com paginação.
- Cancelar item do pedido: `CancelledOrderImpl`, exposto por `PUT /customer/orders/{orderId}/cancelled/{reservationId}`.
- Listar todos os pedidos e pedidos por transporte: `ListAllOrdersImpl` e `ListOrderByTransportImpl`, usados por fluxos administrativos.
- Confirmação de entrega pelo cliente: existem `CustomerConfirmsDelivery` e `CustomerConfirmsDeliveryImpl`, mas não localizei endpoint nem registro/injeção dessa implementação. A classe declara `OrderRepository` sem construtor ou mecanismo de injeção visível; não há evidência de fluxo funcional disponível ao cliente.
- Transições de item: `AwaitingPaymentImpl`, `SeparationOrderImpl`, `TransportOrderImpl`, `DeliveredOrderImpl`, `CancelledOrderImpl`, `OrderStatusAfterInitiatingAnExchangeRequestImpl` e `OrderStatusAfterReviewImpl`.

O estado do agregado `Order` é distinto do estado de cada `OrderItem`. `Order.pay()` valida total positivo e delega a transição para `OrderState`; as transições do item também são mediadas por `ItemState`.

Há testes em `src/test/java/com/cleancode/ecommerce/order/` para pedido, mapper, listagem e estratégia de frete. Não localizei nessa pasta teste das transições dos estados do pedido e dos itens.

## Referências

- [Controller do cliente](infra/controller/OrderController.java)
- [Agregado Order](domain/Order.java)
- [Estados](domain/state/)
- [Use cases](application/usecase/)
- [Visão geral da arquitetura](../../../../../../../doc/docs/architecture/order.md)
