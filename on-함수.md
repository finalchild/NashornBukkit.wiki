`on` 함수는 [[이벤트 처리|이벤트의 이해]]를 위해 사용되는 함수입니다.

# 사용법
`on` 함수의 사용법에는 두 가지가 있습니다.

## `on(event, listener, eventPriority)`
``` javascript
on(PlayerJoinEvent, function(event) {
  event.getPlayer().sendMessage("반갑습니다");
});
```
처럼 사용합니다.

### 인자 목록
* `event`: 이벤트 이름입니다. `PlayerJoinEvent`나 `PlayerJoinEvent.class` 같은 이벤트를 받습니다.
* `listener`: 이벤트가 발생했을 때 행할 동작입니다. 함수를 받습니다.
* `eventPriority`: Bukkit API에서 사용되는 이벤트 중요도(`EventPriority.NORMAL` 등)입니다. 보통 생략합니다.

## 동작`.on(event, eventPriority)`
``` javascript
(function(event) {
  event.getPlayer().sendMessage("반갑습니다");
}).on(PlayerJoinEvent);
```
처럼 사용합니다.

### 인자 목록
* `event`: 이벤트 이름입니다. `PlayerJoinEvent`나 `PlayerJoinEvent.class` 같은 이벤트를 받습니다.
* `eventPriority`: Bukkit API에서 사용되는 이벤트 중요도(`EventPriority.NORMAL` 등)입니다. 보통 생략합니다.

# 처리할 수 있는 이벤트 목록
Bukkit API에서 사용할 수 있는 이벤트 모두를 사용할 수 있습니다.(커스텀 이벤트 포함)

# 동작 작성하기
동작은
``` javascript
function(event) {
  // 동작
}
```
의 형태로 작성하게 됩니다.

## 인자 목록
* `event`: 처리되는 이벤트 객체입니다. `event.getPlayer()`(이벤트에 관련된 플레이어를 가져온다)처럼 이벤트의 정보를 가져오거나 `event.setCancelled(true)`(이벤트를 취소한다)처럼 이벤트의 내용을 바꾸는 데 사용합니다.

## `event` 인자 생략
``` javascript
function() {
  // 동작
}
```
처럼 `event` 인자를 생략해도 됩니다. 동작 코드 안에서 `event` 대신 `this`를 사용하게 됩니다.