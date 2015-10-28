# Recipe using 3x3 grid
```
<recipe id="3x3">
  <lineA>AAA</lineA>
  <lineB>ABA</lineB>
  <lineC>AAA</lineC>
  <output>map</output>
  <outputCount>32</outputCount>
  <inputItems>leather map</inputItems>
  <inputAssociation>A B</inputAssociation>
</recipe>
```

# Recipe using 2x2 grid
```
<recipe id="2x2">
  <lineA>A</lineA>
  <lineB>B</lineB>
  <output>torch</output>
  <outputCount>4</outputCount>
  <inputItems>coal bone</inputItems>
  <inputAssociation>A B</inputAssociation>
</recipe>
```
or
```
<recipe id="2x2">
  <lineA>AB</lineA>
  <lineB>BA</lineB>
  <output>sandstone</output>
  <outputCount>4</outputCount>
  <inputItems>cobblestone sand</inputItems>
  <inputAssociation>A B</inputAssociation>
</recipe>
```

# Recipe using the 'shapeless' option
```
<recipe id="shapeless">
  <output>torch</output>
  <outputCount>4</outputCount>
  <inputItems>paper coal</inputItems>
</recipe>
```

# Recipe for smelting
```
<recipe id="smelting">
 <output>glass</output>
 <outputCount>4</outputCount>
 <inputItems>sandstone</inputItems>
</recipe>
```