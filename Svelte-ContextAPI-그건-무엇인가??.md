## Context API

컨텍스트 API는 components가 데이터, 함수, 이벤트등 많은 내용의 props 전달하지 않고 서로 대화 할 수 있는 메커니즘을 제공합니다.
즉, 컨텍스트 api를 사용하면 props로 일일이 값을 전달하지 않고 컴포넌트에 전체 값을 전달 할 수 있다.

컨텍스트 API에는 setContext와 getContext의 두개의 함수가 있습니다.

> 컴포넌트가 setContext (key, context)를 호출하면 모든 하위 컴포넌트가 const context = getContext (key)를 사용하여 컨텍스트를 검색 할 수 있습니다.


1. setContext

임의의 컨텍스트 오브젝트를 현재 컴포넌트 및 지정된 키와 연관시킵니다. 그런 다음 getContext를 사용하여 components의 하위 compoentns가 컨텍스트를 사용할 수 있습니다.

2. getContext

지정된 키를 사용하여 가장 가까운 상위 components에 속하는 컨텍스트를 검색합니다. 구성 요소 초기화 중에 호출해야합니다


3. const key = {}

만약 컨텍스트의 키값을 객체로 사용하는게 좋다. 왜냐하면 객체 리터럴을 사용한다는 것은 키가 어떤 상황에서도 충돌하지 않도록 보장한다는 것을 의미합니다. 여러 구성 요소 계층에서 작동하는 여러 다른 컨텍스트


```html
<!-- App.svelte -->
<script>
  import Map from "./Map.svelte";
  import MapMarker from "./MapMarker.svelte";
</script>

<map lat="{35}" lon="{-84}" zoom="{3.5}">
  <MapMarker lat="{37.8225}" lon="{-122.0024}" label="Svelte Body Shaping" />
  <MapMarker
    lat="{33.8981}"
    lon="{-118.4169}"
    label="Svelte Barbershop & Essentials"
  />
  <MapMarker lat="{29.7230}" lon="{-95.4189}" label="Svelte Waxing Studio" />
  <MapMarker
    lat="{28.3378}"
    lon="{-81.3966}"
    label="Svelte 30 Nutritional Consultants"
  />
  <MapMarker lat="{40.6483}" lon="{-74.0237}" label="Svelte Brands LLC" />
  <MapMarker lat="{40.6986}" lon="{-74.4100}" label="Svelte Medical Systems" />
</map>
```

```html
<!-- Map svelte -->
<script>
  import { onMount, setContext } from "svelte";
  import { mapbox, key } from "./mapbox.js";

  setContext(key, {
    getMap: () => map
  });

  export let lat;
  export let lon;
  export let zoom;

  let container;
  let map;

  onMount(() => {
    const link = document.createElement("link");
    link.rel = "stylesheet";
    link.href = "https://unpkg.com/mapbox-gl/dist/mapbox-gl.css";

    link.onload = () => {
      map = new mapbox.Map({
        container,
        style: "mapbox://styles/mapbox/streets-v9",
        center: [lon, lat],
        zoom
      });
    };

    document.head.appendChild(link);

    return () => {
      map.remove();
      link.parentNode.removeChild(link);
    };
  });
</script>

<style>
  div {
    width: 100%;
    height: 100%;
  }
</style>

<div bind:this="{container}">
  {#if map}
  <slot></slot>
  {/if}
</div>
```

```html
<!-- MapMarker.svelte -->
<script>
  import { getContext } from "svelte";
  import { mapbox, key } from "./mapbox.js";

  const { getMap } = getContext(key);
  const map = getMap();

  export let lat;
  export let lon;
  export let label;

  const popup = new mapbox.Popup({ offset: 25 }).setText(label);

  const marker = new mapbox.Marker()
    .setLngLat([lon, lat])
    .setPopup(popup)
    .addTo(map);
</script>
```

#### tip - context api vs store

스토어는 앱의 어느 부분에서나 사용할 수 있고 컨텍스트는 구성 요소 및 하위 항목에서만 사용할 수 있다는 점에서 다릅니다. 이것은 하나의 상태가 다른 상태를 방해하지 않고 구성 요소의 여러 인스턴스를 사용하려는 경우 유용합니다. 실제로, 둘을 함께 사용할 수 있습니다. 컨텍스트가 반응하지 않기 때문에 시간이 지남에 따라 변경되는 값은 상점으로 표시되어야합니다.
