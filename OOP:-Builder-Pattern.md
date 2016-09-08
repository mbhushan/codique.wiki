#### Builder pattern builds a complex object using simple objects and using a step by step approach.

[Builder Pattern Demo](https://github.com/mbhushan/codique/tree/master/patt_BuilderPattern/src/com/manib/dhaba)

##### Interfaces:
```
Item:
String name();
float price();
Packaging packing();

=========

Packaging:
String pack();

```

##### Abstract Classes:
```
abstract Burger implements Item:
abstract float price();
public Packing packing() {
    return new Wrapper();
}

===============================

abstract ColdDrink implements Item:
abstract float price();
public Packing packing() {
    return new Bottle();
}
```

##### Classes:
```
a. VegBurger //extends from Burger
b. ChickenBurger //extends from Burger

c. Pepsi //extends ColdDrink
d. Coke // extends ColdDrink

e. Meal // has an list of items in List<Item> items.

f. MealBuilder //builds veg & non-veg meals.

g. MealBuilderClient //demo for the builder pattern.
```