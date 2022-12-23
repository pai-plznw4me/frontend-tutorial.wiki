event.preventDefault() 는 브라우져의 기본 행동들을 방지한다.   
가령 사진을 브라우져에 올리면 브라우져에 사진 창이 뜨는데 그건 브라우져의 기본 동작이다.   
이런 브라우져의 기본 동작을 막고 싶다면 ```e.preventDefault();``` 을 사용하면 된다.  

### example
```javascript
droppable.ondragover = function (e) {
    e.preventDefault();
    $(this).addClass('hover')
    console.log('ondragover')
}
```


### reference
https://stackoverflow.com/questions/30473581/when-to-use-preventdefault-vs-return-false
