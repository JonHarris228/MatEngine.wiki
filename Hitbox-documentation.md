# Hitbox class # 

***

# Public functions # 

* [create_circle]()(_int radius_)
* [create_rectangle]()(_int rows_len, int columns_len_)
* [create_single]()()
* [scale]()(_float multiplicand_)
* [set_geometry]()(_int x_0, int y_0, int w, int h_)
* [set_position]()(_int x_0, int y_0_)
* [set_size]()(_int w, int h_)
* [reset]()()
* [rotate]()(_float degree_)

***

# Variables Documentation # 

## hit_boxes_matrix : int** ##

Output 2-demensional array , size of which always is (_n; 2_), where _n_ - [processed_columns](). 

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



## Hitbox::create_rectangle(_int rows_len, int columns_len_) ##



## Hitbox::create_single() ##




## Hitbox::scale(_float multiplicand_) ##



## Hitbox::set_geometry(_int x_0, int y_0, int w, int h_) ##



## Hitbox::set_position(_int x_0, int y_0_) ##



## Hitbox::set_size(_int w, int h_) ##



## Hitbox::reset() ##



## Hitbox::rotate(_float degree_) ##


