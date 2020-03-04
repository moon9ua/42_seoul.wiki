# printf: 기록

## 20.03.03

**Makefile**

> 현재는 libft를 포함하는 경우의 Makefile 작성도 어렵다. 일단 [이분](https://github.com/Caceresenzo/42/blob/master/ft_printf/Makefile)의 makefile을 참고 중. 왜냐하면 다른분들은 makefile에서 @를 앞에 쓴다거나, echo를 쓴다거나 하기 때문에 아직 잘 모르겠기 때문... 그런데 이분 Makefile이 꽤 마음에 든다. 문법을 배워서 내가 작성할 수 있는 수준은 아니지만, 어쨌거나 베껴써서 사용을 해보았는데 내가 원하는 폴더구조로 자료를 분리해놔서 마음에 들었다. 문법을 배워서 원하는대로 쓸 수 있도록 해보자.

**가변인자 함수**<br>

> [[코딩도장 1]](https://dojang.io/mod/page/view.php?id=577) [[코딩도장 2]](https://dojang.io/mod/page/view.php?id=578) [[참고]](https://norux.me/19)

**스텁(stub) 매개변수**

> [[참고]](https://velog.io/@madpotato1713/%EC%8A%A4%ED%85%81-%EB%A7%A4%EA%B0%9C%EB%B3%80%EC%88%98Stub-parameters-%EB%A7%A4%EA%B0%9C-%EB%B3%80%EC%88%98%EB%AA%85%EC%9D%B4-%EC%97%86%EB%8A%94-%EB%A7%A4%EA%B0%9C-%EB%B3%80%EC%88%98)
> 아마 이 내용은 공부 안해도 될 것 같다. 왜냐하면 외국분들의 코드를 보면 `int ft_printf(const char *format, ...)`으로 프로토타입을 지정해주었다. subject에는 `int ft_printf(const char *, ...)`이어야 한다고 나와있는데, 왜 저렇게 해도 상관없는지는 아직 모르겠다.<br>

**형식지정자와 플래그**

> [[모두의 코드]](https://modoocode.com/35) 몰랐던 것을 정리하면 다음과 같다.<br>
> `u` : 부호가 없는 10진수 정수 형식지정자.<br>
> `x`, `X` : 부호가 없는 16진수 소문자, 대문자 형식지정자.<br>
> `%` : % 다음에 %을 또 써주면 stdout에 %를 출력한다.<br>
> `-` : 필드에서 값을 왼쪽으로 정렬. (기본은 오른쪽)<br>
> `0` : 오른쪽 정렬일 때(-를 쓰지 않았을 때), 공백을 0으로 채운다.<br>
> `*` : 폭. *는 정수로 입력한다.<br>
> `.*` : 정밀도. *는 정수로 입력한다.

## 20.03.04

계-속 코드 짰다. 매개변수가 많아져서 리스트들을 사용. 어렵다 어려워...