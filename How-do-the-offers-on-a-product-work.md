So right now, this is how I plan to implement code for the different offers possible on a product

First lets decide on some terminology or [Ubiquitous Language](http://martinfowler.com/bliki/UbiquitousLanguage.html) in DDD speak.

CartItem ? -- Well looks like the below -- To me it represents a single item in the shopping cart, this will represent one or more quantities of a single product which the user wishes to purchase

![Cart Item](https://github.com/sudarshan89/shoppingcart/blob/master/docs/cart_item.png)

The product may have a offer associated with it (At present i am accounting for just one offer at any given point in time)

So a cart item minimally must have the below

* Quantity
* Product

### The different kinds of offers possible on a product. The different offers inherit from a common interface and form a strategy pattern

![Offers](https://github.com/sudarshan89/shoppingcart/blob/master/docs/offers_strategy.png)

**Standard Offer** -- simple prices: A can of beans costs .65
> Processing -- quantity * product price

***

**X Quantity At Y Price**  -- three for $40 (so what’s the price if I buy 4, or 5?)
> Processing -- Split the single Cart Item into 2 Cart Items, taking the example if the user purchased 10 quantity

> One cart Item holding the quantity on which the offer price is levied and the other cart Item holding the quantity on which the standard price is levied

* > Product Wallet quantity purchased 9 at @ 0 for 3 so total cost 40*3 = 20 (Offer Cost)
* > Product Wallet quantity purchased 1 at @ 8 (Standard Cost)

***

 X Weight At Y -- .99/Kilo (so what does 1.4 Kg cost?) _1Kg Weight At .99 but 400gm is at standard Sales Price _

> Processing -- Again the same thing as above split the single Cart Item into 2 Cart Items.

* > Product Apples quantity purchased 1Kg at @ 0 (Offer Cost)
* > Product Wallet quantity purchased 400gm at @18 (Standard Cost)


Sounds any good ? I have some test cases written up [here](https://github.com/sudarshan89/shoppingcart/blob/master/src/test/java/com/shoppingcart/domain/TestOfferPriceCalculator.java), do you think it has reasonable coverage ? 