on 함수는 [[이벤트 처리|이벤트의 이해]]를 위해 사용되는 함수입니다.

# 사용법
on 함수의 사용법에는 두 가지가 있습니다.

## on(event, listener)
``` javascript
on(PlayerJoinEvent, function(event) {
  event.getPlayer().sendMessage("반갑습니다");
});
```
처럼 사용합니다.

## 함수.on(event)
``` javascript
(function(event) {
  event.getPlayer().sendMessage("반갑습니다");
}).on(PlayerJoinEvent);
```
처럼 사용합니다.

# 처리할 수 있는 이벤트 목록
Bukkit API에서 사용할 수 있는 이벤트 모두를 사용할 수 있습니다.(커스텀 이벤트 포함)