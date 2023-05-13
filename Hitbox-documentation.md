# Hitbox class # 

***

# Public Functions # 

* [create_circle](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxcreate_circleint-radius)(_int radius_)
* [create_rectangle](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxcreate_rectangleint-rows_len-int-columns_len)(_int rows_len, int columns_len_)
* [create_single](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxcreate_single)()
* [scale](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxscalefloat-multiplicand)(_float multiplicand_)
* [set_geometry](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxset_geometryint-x_0-int-y_0-int-w-int-h)(_int x_0, int y_0, int w, int h_)
* [set_position](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxset_positionint-x_0-int-y_0)(_int x_0, int y_0_)
* [set_size](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxset_sizeint-w-int-h)(_int w, int h_)
* [reset](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxreset)()
* [rotate](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxrotatefloat-degree)(_float degree_)

***

# Variables Documentation # 

## hit_boxes_matrix : int** ##

Output 2-demensional array , size of which always is (_n; 2_), where _n_ - [processed_columns](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_columns--int). 

First element _i-th_ row contains quantity of empty cells before current iterated hit-box element. 

Second element _i-th_ row contains quantity of cells that belong to iterated hit-box element.

## columns : int ##

Quantity of columns in paternal matrix.

## processed_columns : int ## 

Quantity of columns in processed matrix and hit-box.

## rows : int ##

Quantity of rows in paternal matrix.

## processed_rows : int ## 

Quantity of rows in processed matrix and hit-box.

## x0 : int ##

Initial x coordinate of paternal matrix.

## processed_x0 : int ##

Initial x coordinate of processed matrix and hit-box.

## y0 : int ##

Initial y coordinate of paternal matrix.

## processed_y0 : int ##

Initial y coordinate of processed matrix and hit-box.

## width : int ##

Width of each cell of paternal matrix.

## processed_width : int ##

Width of each cell of processed matrix and hit-box.

## height : int ##

Height of each cell of paternal matrix.

## processed_height : int ##

Height of each cell only of processed matrix (not of hit-box).

***

# Functions documentation #

## Hitbox::create_circle(_int radius_) ##

Generate _paternal matrix_, _processed matrix_ and [_hit-box_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hit_boxes_matrix--int) in circle form with a given radius.

This function used to initialization work with _hit-box_.

> Recommended to use this function only ones while initializing class object.

**Parameters:**

* _radius : int_ - radius(measurement value - quantity of cells), which describe circle form of matrices and hit-box.

**Usage example:**

```cpp
#include <HitBox.h>

class Object: Hitbox{    // Inheritance by class "Object" of class "Hitbox"
    Object(){    // Constructor of class
        int radius = 5;
        create_circle(radius);    // Creating matrices and hit-box in circle form with radius of 5
    }
}

void main(){
    Object circle_obj;    // Constructor gets called automatically when we create the object of the class
}
```

## Hitbox::create_rectangle(_int rows_len, int columns_len_) ##

Generate _paternal matrix_, _processed matrix_ and [_hit-box_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hit_boxes_matrix--int) in rectangle form with a given quantity of rows and columns.

This function used to initialization work with _hit-box_.

> Recommended to use this function only ones while initializing class object.

**Parameters:**

* _rows_len : int_ - quantity of rows(measurement value - quantity of cells) in matrices and hit-box.
* _columns_len : int_ - quantity of columns(measurement value - quantity of cells) in matrices and hit-box.

**Usage example:**

```cpp
#include <HitBox.h>

class Object: Hitbox{    // Inheritance by class "Object" of class "Hitbox"
    Object(){    // Constructor of class
        int rows = 7;
        int columns = 10;
        create_rectangle(rows, columns);    // Creating matrices and hit-box in rectangle form (7x10)
    }
}

void main(){
    Object rectangle_obj;    // Constructor gets called automatically when we create the object of the class
}
```

## Hitbox::create_single() ##

Generate _paternal matrix_, _processed matrix_ and [_hit-box_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hit_boxes_matrix--int) in size of one cell.

This function used to initialization work with _hit-box_.

> Recommended to use this function only ones while initializing class object.

**Usage example:**

```cpp
#include <HitBox.h>

class Object: Hitbox{    // Inheritance by class "Object" of class "Hitbox"
    Object(){    // Constructor of class
        create_single();    // Creating matrices and hit-box in size of single cell
    }
}

void main(){
    Object simple_obj;    // Constructor gets called automatically when we create the object of the class
}
```

## Hitbox::scale(_float multiplicand_) ##



## Hitbox::set_geometry(_int x_0, int y_0, int w, int h_) ##



## Hitbox::set_position(_int x_0, int y_0_) ##



## Hitbox::set_size(_int w, int h_) ##



## Hitbox::reset() ##



## Hitbox::rotate(_float degree_) ##


