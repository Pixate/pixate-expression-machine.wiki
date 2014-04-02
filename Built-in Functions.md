# Colors

- rgb(red, green, blue) : _object_
    - red, green, and blue are integers in the closed interval [0,255]
- rgba(red, green, blue, alpha) : _object_
    - red, green, and blue are integers in the closed interval [0,255]
    - alpha is a double in the closed interval [0,1]
- hsl(hue, saturation, lightness) : _object_
    - hue is an angle (double) in the half-open interval [0,360)
    - saturation is a double in the closed interval [0,1]
    - lightness is a double in the closed interval [0,1]
- hsla(hue, saturation, lightnss, alpha) : _object_
    - hue is an angle (double) in the half-open interval [0,360)
    - saturation is a double in the closed interval [0,1]
    - lightness is a double in the closed interval [0,1]
    - alpha is a double in the closed interval [0,1]
- hsb(hue, saturation, brightness) : _object_
    - hue is an angle (double) in the half-open interval [0,360)
    - saturation is a double in the closed interval [0,1]
    - brightness is a double in the closed interval [0,1]
- hsba(hue, saturation, brightness, alpha) : _object_
    - hue is an angle (double) in the half-open interval [0,360)
    - saturation is a double in the closed interval [0,1]
    - brightness is a double in the closed interval [0,1]
    - alpha is a double in the closed interval [0,1]

# Geometry

- point(x, y) : _object_
    - x and y are doubles
- size(width, height) : _object_
    - width and height are doubles
- rect(x, y, width, height) : _object_
    - x, y, width, and height are doubles

# Math

- abs(a) : _double_
    - a is a double
- clamp(value, low = 0, high = 1, clampResult = false) : _double_
    - value, low, and high are doubles
    - clampResult is a boolean
- distance(x1, y1, x2, y2) : _double_
    - x1, y1, x2, and y2 are doubles
- max(a, b) : _double_
    - a and b are doubles
- min(a, b) : _double_
    - a and b are doubles
- normalize(value, low, high) : _double_
    - value, low, and high are doubles
- lerp(start, end, t) : _double_
    - start, end, and t are doubles
    - t is expected to be in the close interval [0,1]
- map(value, start1, end1, start2, end2, clampResult = false) : _double_
    - value, start1, end1, start2, and end2 are doubles
    - clampResult is a boolean

# URLs

- url(part+) : _string_
    - Each part will be treated as a string value
    - All parts will be joined without a delimiter between them