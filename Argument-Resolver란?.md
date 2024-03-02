## Argument Resolver

잔디일기 서비스는 로그인을 한 사용자만이 이용할 수 있어 controller에서 사용자 검증을 해야 합니다.

JWT 토큰과 함께 요청이 들어오면 토큰이 유효한 토큰인지 검증을 거친 후, 토큰에 저장된 id를 꺼내 로그인 유저 객체로 만들어 내는 과정이 필요합니다.

이러한 경우, 토큰을 검증하고 로그인 유저 객체로 변환하는 과정을 모든 컨트롤러마다 구현해야 합니다. 

그러면 사용자 검증이 필요한 컨트롤러에 중복 코드가 생기고, 컨트롤러의 책임이 증가하게 되므로 Argument Resolver를 사용하려고 합니다.

### 예시

```java
@GetMapping("/me")
public void findMemberOfMine(@AuthenticationMember AuthMemberPayload payload) {
    Member member = memberService.findMember(payload.id());
}
```

해당 어노테이션을 사용하여 유저 id 값이 들어있는 dto를 사용하면 됩니다.
