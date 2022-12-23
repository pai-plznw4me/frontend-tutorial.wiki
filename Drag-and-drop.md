Drag and Drop api 에 대해 설명 한다. 

## Index 
1. div 에 drag and drop event 적용하기
2. drag and drop events
3. drag and drop 예제

## 1. div 에 drag and drop event 적용하기
### event 적용 방법 1 
```html
<div id="drop" class="drop-area ui-widget-header">
    <div class="drop-area-label">Drop image here</div>
</div>
```
```javascript
var droppable = $("#drop")[0];
droppable.ondragover = function(e){ //<- event 인자를 줄수도 있고 안줄수도 있다.
    $(this).addClass('hover')
    return false
}
```
### event 적용 방법 2
```
<div id="droptarget" ondrop="drop(event)" ondragover="allowDrop(event)"></div>
```

### event 객체 내부 정보
<img width="947" alt="스크린샷 2022-12-23 오후 3 08 52" src="https://user-images.githubusercontent.com/47386996/209281568-25d94797-e0e2-4adc-a9a3-364dd1e30f58.png">


## 2. drag and drop events

이벤트 | 설명
-- | --
dragstart | 사용자가 객체(object)를 드래그하려고 시작할 때 발생함.
dragenter | 마우스가 대상 객체의 위로 처음 진입할 때 발생함.
dragover | 드래그하면서 마우스가 대상 객체의 위에 자리 잡고 있을 때 발생함.
drag | 대상 객체를 드래그하면서 마우스를 움직일 때 발생함.
drop | 드래그가 끝나서 드래그하던 객체를 놓는 장소에 위치한 객체에서 발생함.
dragleave | 드래그가 끝나서 마우스가 대상 객체의 위에서 벗어날 때 발생함.
dragend | 대상 객체를 드래그하다가 마우스 버튼을 놓는 순간 발생함.



## 3. drag and drop 예제
https://www.w3schools.com/jsref/tryit.asp?filename=tryjsref_ondragover


### Reference
- http://www.tcpschool.com/html/html5_api_dragAndDrop
- https://www.w3schools.com/jsref/tryit.asp?filename=tryjsref_ondragover