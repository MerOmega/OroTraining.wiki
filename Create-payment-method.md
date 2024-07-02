Create a new payment method called “on Delivery”. This new method need to be implemented by integration following Oro rules. This payment method will support 2 actions PURCHASE and CHARGE. When the customer select this method and finish the checkout the transaction will remain as PURCHASE.
We have to implement an entity listener for Orders, so when the order with this payment method change the internal status to SHIPPED we have to implemente the CHARGE action for the method.

[How to create a payment method](https://doc.oroinc.com/5.1/backend/extend-commerce/payment/#create-payment-method-integrations)

Follow the documentation to create a payment method, the last part is wrong as obviously the layout.html is a yaml file.

This also was missing in the documentation which you will need to inject the view factory in the other services

````yaml
            fantasy_on_delivery.factory.method_view.on_delivery:
              class: Fantasy\Bundle\DemoBundle\PaymentMethod\View\Factory\OnDeliveryViewFactory
    public: false
````

For the event listener is just doctrine, except for the PaymentTransaction part, when you create the transaction you need to set the payment method and the action, and when you update the order you need to check if the payment method is the one you are looking for and the status is shipped, then you need to update the transaction to charge, also you need to set the transaction as father modified one.
