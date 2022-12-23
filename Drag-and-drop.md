Drag and Drop api 에 대해 설명 한다. 

## Index 
1. div 에 drag and drop event 적용하기
2. 


### 1. div 에 drag and drop event 적용하기
```html
<div id="drop" class="drop-area ui-widget-header">
    <div class="drop-area-label">Drop image here</div>
</div>
```
```javascript
var droppable = $("#drop")[0];
droppable.ondragover = function(){
    $(this).addClass('hover')
    return false
}
```


### Reference
http://www.tcpschool.com/html/html5_api_dragAndDrop