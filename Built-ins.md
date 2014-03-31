# Built-in Types

## Array

### Methods

- forEach(func(_element_, _index_))
- length():_uint_
- map(func(_element_, _index_):_any_):_array_
- pop():any
- push(_any_)
- reduce(func(_any_, _any_, _index_), _first_):_any_
- reverse()
- shift(_any_)
- unshift():_any_

## Block

no methods

## Boolean

no methods

## Double

no methods

## Function

no methods

## Mark

no methods

## Null

no methods

## Object

### Methods

- forEach(func(_string_, _any_, _index_))
- length():_uint_
- reverse()

## String

no methods

## Undefined

no methods

# Built-in Functions

## Colors

- rgb(red, green, blue)
- rgba(red, green, blue, alpha)
- hsl(hue, saturation, lightness)
- hsla(hue, saturation, lightnss, alpha)
- hsb(hue, saturation, brightness)
- hsba(hue, saturation, brightness, alpha)

## Geometry

- point(x, y)
- size(width, height)
- rect(x, y, width, height)

## Math

- abs(a)
- clamp(value, low = 0, high = 1, clampResult = false)
- distance(x1, y1, x2, y2)
- max(a, b)
- min(a, b)
- normalize(value, low, high)
- lerp(start, end, t)
- map(value, start1, end1, start2, end2, clampResult = false)

# Constants

## Colors

- black       = rgb(0, 0, 0)
- blue        = rgb(0, 0, 255)
- darkGrey    = rgb(169, 169, 169)
- green       = rgb(0, 128, 0)
- orange      = rgb(255, 165, 0)
- red         = rgb(255, 0, 0)
- white       = rgb(255, 255, 255)
- yellow      = rgb(255, 255, 0)

## Math

- E                = e
- LOG2E            = log2(e)
- LOG10E           = log10(e)
- LN2              = loge(2)
- LN10             = loge(10)
- PI               = pi
- π                = pi
- PI_OVER_TWO      = pi/2
- PI_OVER_FOUR     = pi/4
- ONE_OVER_PI      = 1/pi
- TWO_OVER_PI      = 2/pi
- TWO_OVER_SQRT_PI = 2/sqrt(pi)
- SQRT2            = sqrt(2)
- ONE_OVER_SQRT2   = 1/sqrt(2)
