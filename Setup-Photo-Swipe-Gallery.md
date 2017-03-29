## Setup Photo Swipe Gallery

Novgolf uses photoswipe libraries to create a full-screen slider that is compatible with desktop or mobile browser. To setup, create a div with class 'photo-swipe-gallery' and the div must contain links with the following data attributes:
### Required
Include the photo-swipe template in the page where the gallery is to be located

    = render :file => "layouts/photoswipe.template"

### Link Attributes

| Attributes | Description |
| ---------- |:-----------:|
| size | The size of the image. You can use photo.size function to get the size
| title | The caption that will be use. You can use photo.title to get the caption

### Image Attributes
| Attributes | Description |
| ---------- |:-----------:|
| index | the index of the picture. in the collection, you can use photos.each_with_index to generate the appropriate index

### Example (HAML)

      - photos = GolfClub.last.photos.order(:sequence => :desc)
      .card-columns-3.photo-swipe-gallery#gallery-1
        - photos.each_with_index do |photo, index|
          .card{style:'display:inline-block;'}
            %a{href:photo.avatar.url, data:{index:index, title:photo.caption,size:photo.size}}
              %img.w-100{src:photo.avatar.thumb400.url, data:{index:index}}


## Using link or button to start the gallery
After the gallery has been setup, you can insert data-toggle='photo-swipe-gallery' to trigger the gallery. Use data-target or href when using a button or link to point to the gallery that you want.

The link will launch the first photo in the gallery.

### Examples:-
      %button.btn.btn-primary{type:'button', data:{toggle:'photo-swipe-gallery', target:'#gallery-1'}} Start Photoswipe
      %a.btn.btn-primary{ data:{toggle:'photo-swipe-gallery'}, href:'#gallery-1'} Start PhotoSwipe

