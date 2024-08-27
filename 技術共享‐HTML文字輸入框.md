## Super simple WYSIWYG Editor

https://github.com/summernote/summernote/

### 1. head加入JS/CSS
```
<!-- include libraries(jQuery, bootstrap) -->
<script type="text/javascript" src="//code.jquery.com/jquery-3.6.0.min.js"></script>
<link rel="stylesheet" href="//cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" />
<script type="text/javascript" src="cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js"></script>

<!-- include summernote css/js-->
<link href="summernote-bs5.css" rel="stylesheet">
<script src="summernote-bs5.js"></script>
```

### 2. body內加入div
```
<div id="summernote">Hello Summernote</div>
```
<br>文字會顯示在編輯框內, 應該可以預設空白

### 3. 加入scrpit, 並取得輸入框內的HTML
```
<script>
$(document).ready(function() {
  $('#summernote').summernote();
});
var html = $('#summernote').summernote('code');
</script>
```
### 4.要確認相對應的cdn是否都有引用到
<br>在公版AdminLTE模板內引用是正常的
