# lightbox

The original Lightbox: a modal image gallery (lightbox). Combines code from Modals and Slideshows to create the lightbox.

A Pen created on CodePen.

Original URL: [https://codepen.io/Krrissje/pen/XJmNdPj](https://codepen.io/Krrissje/pen/XJmNdPj).

## Installation and embed

Add the stylesheet link inside your page’s `<head>`:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/King-Metallion/lightbox/style.css">
```

Add the script before the closing `</body>` tag:

```html
<script src="https://cdn.jsdelivr.net/gh/King-Metallion/lightbox/script.js"></script>
```

Here is a minimal two-image example. Replace the image paths with your own:

```html
<div class="row">
  <div class="column">
    <img src="images/photo-1-thumb.jpg"
         onclick="openModal(); currentSlide(1)"
         class="hover-shadow" alt="Photo 1">
  </div>
  <div class="column">
    <img src="images/photo-2-thumb.jpg"
         onclick="openModal(); currentSlide(2)"
         class="hover-shadow" alt="Photo 2">
  </div>
</div>

<div id="myModal" class="modal">
  <span class="close cursor" onclick="closeModal()">&times;</span>
  <div class="modal-content">
    <div class="mySlides">
      <img src="images/photo-1.jpg" style="width:100%" alt="Photo 1">
    </div>
    <div class="mySlides">
      <img src="images/photo-2.jpg" style="width:100%" alt="Photo 2">
    </div>

    <a class="prev" onclick="plusSlides(-1)">&#10094;</a>
    <a class="next" onclick="plusSlides(1)">&#10095;</a>

    <div class="caption-container">
      <p id="caption"></p>
    </div>

    <img class="demo" src="images/photo-1-thumb.jpg"
         onclick="currentSlide(1)" alt="Photo 1">
    <img class="demo" src="images/photo-2-thumb.jpg"
         onclick="currentSlide(2)" alt="Photo 2">
  </div>
</div>
```

Each `.mySlides` image needs a matching `.demo` thumbnail with an `alt` value for the caption. The gallery also needs an element with `id="myModal"` and a caption element with `id="caption"`.

The script provides `openModal()` and `closeModal()` to show or hide the lightbox, `currentSlide(n)` to select an image, and `plusSlides(n)` to move between images. Call `openModal()` and `currentSlide(n)` when a gallery image is clicked.
