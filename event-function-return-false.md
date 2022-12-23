event function 의 return 값으로 false 을 주면 아래 3가지 실행을 하지 않는다.

1. event.preventDefault() – It stops the browsers default behaviour.
2. event.stopPropagation() – It prevents the event from propagating (or “bubbling up”) the DOM.
3. Stops callback execution and returns immediately when called.

