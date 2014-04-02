# Colors

- rgb(red, green, blue) : _object_
- rgba(red, green, blue, alpha) : _object_
- hsl(hue, saturation, lightness) : _object_
- hsla(hue, saturation, lightnss, alpha) : _object_
- hsb(hue, saturation, brightness) : _object_
- hsba(hue, saturation, brightness, alpha) : _object_

# Geometry

- point(x, y) : _object_
- size(width, height) : _object_
- rect(x, y, width, height) : _object_

# Math

- abs(a) : _double_
- clamp(value, low = 0, high = 1, clampResult = false) : _double_
- distance(x1, y1, x2, y2) : _double_
- max(a, b) : _double_
- min(a, b) : _double_
- normalize(value, low, high) : _double_
- lerp(start, end, t) : _double_
- map(value, start1, end1, start2, end2, clampResult = false) : _double_

# URLS

- url(part+) : _string_
    - Each part will be treated as a string value
    - All parts will be joined without a delimiter between them