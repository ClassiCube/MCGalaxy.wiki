Brushes allow you to alter the output blocks of [[draw operations|Drawing#drawing-commands]].

#### `/Brush [brush name]`
Sets your brush to the given brush

#### `/Brushes`
Lists all available brushes

## Brush arguments
Some brushes allow providing additional/parameters for configuration.

There are two ways to provide brush arguments:
* When doing draw operation - e.g. `/z white black`
* As default brush arguments - e.g. `/brush checkered white black`

For example:<br>
`/brush checkered white black`<br>
`/z`<br>
is equivalent to doing<br>
`/brush checkered`<br>
`/z white black`<br>

# List of Brushes

TODO mention player is holding stone block

TODO example screenshot before brushes

## Solid Brush

Outputs a single block pattern

### Usage

#### `/z`

Uses your currently held block for the single block

#### `/z [block]`

Uses the provided block name or ID for the single block

### Examples

* `/z` 

![image](https://user-images.githubusercontent.com/6509348/190856648-4a28808b-ff00-4d53-bc26-2f7977e9ba90.png)
* `/z bedrock`

![image](https://user-images.githubusercontent.com/6509348/190856629-bd7861bd-e8fb-4580-8ac6-d3d0fa915955.png)

## Checkered Brush

Outputs an alternating checkerboard pattern

### Usage

#### `/z [block1] [block2]`

## Striped Brush

Outputs an alternating striped pattern

### Usage

## Paste Brush

### Usage

## Replace Brush

### Usage

## ReplaceNot Brush

### Usage

## Rainbow Brush

Outputs an alternating rainbow pattern

### Usage

## Grayscale rainbow Brush

Outputs an alternating grayscale rainbow pattern

### Usage

## Random Brush

### Usage

## Cloudy Brush

### Usage