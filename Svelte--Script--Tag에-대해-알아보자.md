## <script> 태그

script 블록에는 구성 요소 인스턴스가 생성 될 때 실행되는 JavaScript가 포함됩니다. 

> svelte script에는 4가지 규칙이 존재합니다.

### 1. export는 컴포넌트의 props를 생성한다.

Svelte는 export를 사용해서 변수를 속성 또는 props로 나타냅니다.  
즉, props는 컴포넌트를 사용하는 곳에서 접근이 가능합니다.

```html
<script>
	export let foo;

	// Values that are passed in as props
	// are immediately available
	console.log({ foo });
</script>
```

그리고 props는 기본값을 지정할 수 있습니다.

```html
<script>
	export let bar = 'optional default value';
	export let baz = undefined;
</script>
```

class, const, function은 읽기 전용입니다. 그래서 props로 전달이 안되는데 변수값에 함수를 담아서 props로
전달하는 형태는 전달이 됩니다. 또한 이름도 변경이 가능한데 { a as rename } 이런식으로 변경이 가능합니다.

```html
<script>
  // these are readonly
  export const thisIs = "readonly";

  export function greet(name) {
    alert(`hello ${name}!`);
  }

  // this is a prop
  export let format = n => n.toFixed(2);
</script>
```
