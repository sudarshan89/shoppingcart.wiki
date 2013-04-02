So right now, my idea on how to implement the strategies to have the different kinds of offers working looks like the following,

First lets decide on some terminology or [Ubiquitous Language](http://martinfowler.com/bliki/UbiquitousLanguage.html) in DDD speak.

CartItem ? -- Well looks like the below -- To me it represents a single item in the shopping cart, this will represent one or more quantities of a single product which the user wishes to purchase

![Shopping Cart](http://s7.postimg.org/4fv2a70zv/gucci_com_1.jpg)



Standard Offer -- simple prices: this can of beans costs .65
2) X Quantity At Y Price -- three for a dollar (so what’s the price if I buy 4, or 5?)
3 Quantity At $1 Price but the 4th is at the standard Sales Price
3) X Weight At Y -- .99/Kilo (so what does 1.4 Kg cost?) _1Kg Weight At .99 but 400gm is at standard Sales Price _