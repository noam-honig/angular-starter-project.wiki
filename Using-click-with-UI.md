```ts
@Entity("customers", { allowApiCrud: true })
export class Customer {
  @Fields.uuid()
  id!: string;
  @Fields.string()
  name = '';
  @Fields.string()
  city = '';
}
@Entity("orders", { allowApiCrud: true })
export class Order {
  @Fields.uuid()
  id!: string;


  @Field<Order>(() => Customer, {

    // added how a field will be selected - 
    //to the customer field in the orders table
    clickWithUI: async (ui, order) => {
      // fetch customers from server
      const customers = await remult.repo(Customer).find();

      ui.selectValuesDialog({
        values: customers.map(c => ({ caption: c.name, customer: c })),
        onSelect: item => {
          order.customer = item.customer
        }
      })
    }
  })
  customer!: Customer

```