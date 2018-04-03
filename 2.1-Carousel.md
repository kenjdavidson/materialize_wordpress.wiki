# Carousel

The Carousel component is available for display.  When working with the Carousels you can provide: the ID attribute, which will be passed to <div>; the slider attribute, which will add the carousel-slider class to the <div>.  More information about the carousel can be found [http://materializecss.com/carousel.html](http://materializecss.com/carousel.html).

Carousel-item elements can be added in a number of ways:

## Blocks

Blocks can be used to display any content within the rotation.  This is done by building carousel items with HTML content.

```
[mdw-carousel
  id="mycarousel"
  slider=[true | false]
  classes="list of extra-classes"    
]
  [mdw-carousel-item]  <h4>Item 1</h4>
    <p>This is something for item 1</p>[/mdw-carousel-item]
  [mdw-carousel-item]  <h4>Item 1</h4>
    <p>This is something for item 1</p>[/mdw-carousel-item]
    
[/mdw-carousel]
```

Instead of HTML blocks, direct images can be references:

```
[mdw-carousel
  id="mycarousel"
  slider=[true | false]
  classes="list of extra-classes"    
]
  [mdw-carousel-item]<img src=""/>[/mdw-carousel-item]
  [mdw-carousel-item]<img src=""/>[/mdw-carousel-item]
    
[/mdw-carousel]
```

## Media

Media can be added individually using the specific IDs from the gallery.

```
[mdw-carousel
  id="mycarousel"
  slider=[true | false]
  classes="list of extra-classes"    
]
  [gallery sizes="thumbnail|full" ids="###,###,###,###"]
[/mdw-carousel]
```

