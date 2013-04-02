So right now, my idea on how to implement the strategies to have the different kinds of offers working looks like the following,

First lets decide on some terminology or [Ubiquitous Language](http://martinfowler.com/bliki/UbiquitousLanguage.html) in DDD speak.

CartItem ? -- Well looks like the below -- To me it represents a single item in the shopping cart, this will represent one or more quantities of a single product which the user wishes to purchase

![Shopping Cart](http://s7.postimg.org/4fv2a70zv/gucci_com_1.jpg)

The product may have a offer associated with it (At present i am accounting for just one offer at any given point in time)

So a cart item minimally must have the below

* Quantity
* Product

**Standard Offer** -- simple prices: this can of beans costs .65
> Processing -- quantity * product price

***

**X Quantity At Y Price**  -- three for a dollar (so what’s the price if I buy 4, or 5?)
> Processing -- Split the single Cart Item into multiple Cart Items, taking the above example if the user purchased 5 quantity

> Product Wallet quantity purchased 3 at @ $40 (Offer Cost)
> Product Wallet quantity purchased 1 at @ $18 (Standard Cost)
> Product Wallet quantity purchased 1 at @ $18 (Standard Cost)

3) X Weight At Y -- .99/Kilo (so what does 1.4 Kg cost?) _1Kg Weight At .99 but 400gm is at standard Sales Price _

> Processing -- Again the same thing as above split the single Cart Item into multiple Cart Items.
> Product Apples quantity purchased 1Kg at @ $30 (Offer Cost)
> Product Wallet quantity purchased 400gm at @18 (Standard Cost)
