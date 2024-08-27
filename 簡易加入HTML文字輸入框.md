https://github.com/summernote/summernote/

#1 加入JS/CSS
`<!-- include libraries(jQuery, bootstrap) -->`
`<script type="text/javascript" src="//code.jquery.com/jquery-3.6.0.min.js"></script>`
`<link rel="stylesheet" href="//cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" />`
`<script type="text/javascript" src="cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js"></script>`

`<!-- include summernote css/js-->`
`<link href="summernote-bs5.css" rel="stylesheet">`
`<script src="summernote-bs5.js"></script>`

#2 HTML加入div
`<div id="summernote">Hello Summernote</div>`

#3 加入jQuery

`<script>`
`$(document).ready(function() {`
  `$('#summernote').summernote();`
`});`
`var html = $('#summernote').summernote('code');`
`</script>`
