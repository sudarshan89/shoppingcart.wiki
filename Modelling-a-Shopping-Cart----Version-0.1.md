Complete kata available [Code Kata One - Supermarket Pricing](http://codekata.pragprog.com/2007/01/code_kata_one_s.html)

A large number of solutions for you're reference [available here](http://lmgtfy.com/?q=super+market+pricing+code+kata#)

This is kind of version 0.1 , basically documenting my solution till date just to get some feedback and probably get some of you interested in forking out a shopping cart for yourselves.

I will just re-iterate some of the key requirements

* simple prices: this can of beans costs .65. Other things have more complex prices. For example:
* three for a dollar (so what’s the price if I buy 4, or 5?)
* .99/pound (so what does 4 ounces cost?)
* buy two, get one free (so does the third item have a price?)

## Key points I gathered in order to have a decent solution

* Product should have a Sales Price distinct from its Purchase Price.

* Sales Price gets affected based on the Offer currently available on the Product the Purchase Price always remains as is.

**Types of Offers**

*  1) Standard Offer -- simple prices: this can of beans costs .65. 
*  2) X Quantity At Y Price -- three for a dollar (so what’s the price if I buy 4, or 5?)     
     _3 Quantity At $1 Price but the 4th is at the standard Sales Price_
*  3) X Weight At Y -- .99/Kilo (so what does 1.4 Kg cost?) 
    _1Kg Weight At .99 but 400gm is at standard Sales Price _
*  4) Buy X get Y Free (of the same product) -- Buy 2 get 1 Free (Not covered yet)

### My take on modelling the offers, we have four algorithms for offers, so each is represented by a class.

Each of the above four offers represents a distinct algorithm and hence can be modeled using the [strategy pattern](http://en.wikipedia.org/wiki/Strategy_pattern) as below

![Offers](http://s24.postimg.org/6zww1wkyd/offers.png)

The language to describe a shopping cart could sound something like the below

> The shopping cart is a collection of cart Items, where each cart Item can have one or more quantities of a given product.

Given the above requirement I came up with the following.

![Cart Item](http://s15.postimg.org/z1asn7nyj/cartitem.png)


## What is yet to be done

* How does the product become aware of the offer applicable ?

* Can a product have more than 1 valid offer at any given time ?

* Buy X get Y Free (of the different product) -- Buy two pants and get 1 shirt free ?

* Does the Unit class make any sense ?

* A more detailed wiki especially some additional documentation on how the Offer strategies work ,probably with a better class diagram (Will try to push out today)