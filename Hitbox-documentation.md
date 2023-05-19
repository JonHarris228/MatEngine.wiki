# Hitbox class # 

***

# Public Functions #
| | | 
|----:|:--------|
| void | [create_circle](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxcreate_circleint-radius)(_int radius_) |
| void | [create_rectangle](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxcreate_rectangleint-rows_len-int-columns_len)(_int rows_len, int columns_len_) |
| void | [create_single](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxcreate_single)() |
| void | [scale](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxscalefloat-multiplier)(_float multiplier_) |
| void | [set_geometry](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxset_geometryint-x_0-int-y_0-int-w-int-h-bool-change_processed_values--true)(_int x_0, int y_0, int w, int h, bool change_processed_values = true_) |
| void | [set_position](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxset_positionint-x_0-int-y_0-bool-change_processed_values--true)(_int x_0, int y_0, bool change_processed_values = true_) |
| void | [set_size](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxset_sizeint-w-int-h-bool-change_processed_values--true)(_int w, int h, bool change_processed_values = true_) |
| void | [reset](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxreset)() |
| void | [rotate](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxrotatefloat-degree)(_float degree_) |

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

## Hitbox::scale(_float multiplier_) ##

Scaling [_processed_width_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_width--int) and [_processed_height_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_height--int) via multiplication [_height_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#height--int) and [_width_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#width--int) on given _multiplier_.

> Before use this function, its needed to initialize matrices\`s and hit-box\`s sizes via [_set_size_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxset_sizeint-w-int-h), [_set_geometry_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxset_geometryint-x_0-int-y_0-int-w-int-h) or manually.\
Also look at [_reset_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#hitboxreset).

**Parameters:**

* _multiplier : float_ - multiplier by which  _width_ and _height_ will be multiplied. Value of 0 or less will broke code.

**Usage example:**

```cpp
#include <HitBox.h>
#include <iostream>

class Object: Hitbox{    // Inheritance by class "Object" of class "Hitbox"
    Object(){    // Constructor of class
        int rows = 7;
        int columns = 10;
        create_rectangle(rows, columns);    // Initialize work with hit-box
    }
}

void main(){
    Object rectangle_obj;
    rectangle_obj.set_size(3, 2);    // Initializing matrices sizes
    std::cout << rectangle_obj.processed_width << ' ' << rectangle_obj.processed_height << '\n';
    // Output: 3 2

    rectangle_obj.scale(2.7);
    std::cout << rectangle_obj.processed_width << ' ' << rectangle_obj.processed_height << '\n';
    // Output: 8 5

    rectangle_obj.scale(1.);    // or use rectangle_obj.reset(), which is better
    std::cout << rectangle_obj.processed_width << ' ' << rectangle_obj.processed_height << '\n';
    // Output: 3 2

    rectangle_obj.scale(0.5);
    std::cout << rectangle_obj.processed_width << ' ' << rectangle_obj.processed_height << '\n';
    // Output: 2 1
}
```

## Hitbox::set_geometry(_int x_0, int y_0, int w, int h, bool change_processed_values = true_) ##

Set hit-box size and position.

> Also look at [_set_position_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation/_edit#hitboxset_positionint-x_0-int-y_0) and [_set_size_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation/_edit#hitboxset_sizeint-w-int-h).

**Parameters:**

* _x_0 : int_ - value , that assign to [_x0_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#x0--int) and [_processed_x0_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_x0--int).
* _y_0 : int_ - value , that assign to [_y0_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#y0--int) and [_processed_y0_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_y0--int).
* _w : int_ - value , that assign to [_width_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#width--int) and [_processed_width_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_width--int).
* _h : int_ - value , that assign to [_height_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#height--int) and [_processed_height_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_height--int).
* _change_processed_values : bool = true_ - if this parameter is true, values with prefix _processed_ will changing too. If value is false, changing will only _paternal values_.

**Usage example:**

```cpp
#include <HitBox.h>

class Object: Hitbox{    // Inheritance by class "Object" of class "Hitbox"
    Object(){    // Constructor of class
        int rows = 7;
        int columns = 10;
        create_rectangle(rows, columns);    // Initialize work with hit-box
    }
}

void main(){
    Object rectangle_obj;
    x = 10;
    y = 5;
    width = 20;
    height = 5;
    rectangle_obj.set_geometry(x, y, width, height);
```

## Hitbox::set_position(_int x_0, int y_0, bool change_processed_values = true_) ##

Set hit-box position.

**Parameters:**

* _x_0 : int_ - value , that assign to [_x0_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#x0--int) and [_processed_x0_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_x0--int).
* _y_0 : int_ - value , that assign to [_y0_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#y0--int) and [_processed_y0_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_y0--int).
* _change_processed_values : bool = true_ - if this parameter is true, values with prefix _processed_ will changing too. If value is false, changing will only _paternal values_.


**Usage example:**

```cpp
#include <HitBox.h>

class Object: Hitbox{    // Inheritance by class "Object" of class "Hitbox"
    Object(){    // Constructor of class
        int rows = 7;
        int columns = 10;
        create_rectangle(rows, columns);    // Initialize work with hit-box
    }
}

void main(){
    Object rectangle_obj;
    x = 10;
    y = 5;
    rectangle_obj.set_position(x, y);
```

## Hitbox::set_size(_int w, int h, bool change_processed_values = true_) ##

Set hit-box size.

**Parameters:**

* _w : int_ - value , that assign to [_width_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#width--int) and [_processed_width_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_width--int).
* _h : int_ - value , that assign to [_height_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#height--int) and [_processed_height_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_height--int).
* _change_processed_values : bool = true_ - if this parameter is true, values with prefix _processed_ will changing too. If value is false, changing will only _paternal values_.

**Usage example:**

```cpp
#include <HitBox.h>

class Object: Hitbox{    // Inheritance by class "Object" of class "Hitbox"
    Object(){    // Constructor of class
        int rows = 7;
        int columns = 10;
        create_rectangle(rows, columns);    // Initialize work with hit-box
    }
}

void main(){
    Object rectangle_obj;
    width = 20;
    height = 5;
    rectangle_obj.set_size(width, height);
```

## Hitbox::reset() ##

Reset [_processed width_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_width--int) and [_processed height_](https://github.com/JonHarris228/MatEngine/wiki/Hitbox-documentation#processed_height--int) to _paternal values_.

**Usage example:**

```cpp
#include <HitBox.h>

class Object: Hitbox{    // Inheritance by class "Object" of class "Hitbox"
    Object(){    // Constructor of class
        int rows = 7;
        int columns = 10;
        create_rectangle(rows, columns);    // Initialize work with hit-box
    }
}

void main(){
    Object rectangle_obj;
    width = 20;
    height = 5;
    rectangle_obj.set_size(width, height);
    rectangle_obj.processed_width += 3;
    // processed_width equal 23
    rectangle_obj.reset();
    // processed_width equal 20
```

## Hitbox::rotate(_float degree_) ##



**Parameters:**



**Usage example:**


