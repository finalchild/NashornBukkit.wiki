onCommand 함수는 [[명령어 등록|명령어 등록하기]]을 위해 사용되는 함수입니다.

# 사용법
onCommand 함수의 사용법에는 두 가지가 있습니다.

## onCommand(name, executor)
``` javascript
onCommand("hi", function(src, args) {
  src.sendMessage("좋은 하루 보내세요^^");
});
```
처럼 사용합니다.

### 인자 목록
* `name`: 명령어 이름입니다. '/'를 빼고 적습니다. 예를 들어 "/hi" 명령어를 등록하고 싶다면 "hi"를 적습니다.
* `executor`: 명령어가 보내졌을 때 행할 동작입니다. 함수를 받습니다.

## <Function>.onCommand(name)
``` javascript
(function(src, args) {
  src.sendMessage("좋은 하루 보내세요^^");
}).onCommand("hi");
```
처럼 사용합니다.

### 인자 목록
* `name`: 명령어 이름입니다. '/'를 빼고 적습니다. 예를 들어 "/hi" 명령어를 등록하고 싶다면 "hi"를 적습니다.

# 동작 작성하기
동작은
``` javascript
function(src, args) {
  // 동작
}
```
의 형태로 작성하게 됩니다.
## 인자 목록
* `src`: 명령어를 보낸 [`CommandSender`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/command/CommandSender.html)입니다. 보통 플레이어나 서버 콘솔입니다.
* `args`: 명령어에 따라온 인자들의 문자열 배열입니다. 예를 들어 "/hi finalchild you suck"이라는 명령어가 보내졌다면 args에는 `["finalchild", "you", "suck"]`이 들어갑니다.