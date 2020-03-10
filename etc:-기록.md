# etc: 기록

- **SSH**

  > [[backlog-SSH 접속 설정]](https://backlog.com/git-tutorial/kr/reference/ssh.html)

- 내 환경(우분투?)에서는 sh를 그냥 실행시키면 \n같은 문자가 제대로 작동하지 않는다. 따라서 `shopt -s xpg_echo`을 해준 뒤, `. mysh.sh`와 같은 형태로 실행시켜야 하는 듯 하다. [[참고\]](https://superuser.com/questions/256465/echo-newline-character-not-working-in-bash)

- **.gitignore**

  >  repository 내의 루트 디렉토리에서만 유효한 듯 하다. 따라서 폴더별 사용은 `get_next_line/디렉토리/`, `libft/파일명` 식으로 한다. [[참고\]](https://nesoy.github.io/articles/2017-01/Git-Ignore)

  > 모든 하위 디렉토리를 무시하고 싶으면, `get_next_line/*/`와 같이 한다. 그러나 libft를 제외한 모든 하위 디렉토리를 무시하는 법을 모르겠다.

  > [[참고]](https://dololak.tistory.com/306) 내가 원했던 것은 다음과 같이 실행할 수 있다.
  >
  > ```
  > # libft를 제외한 하위 디렉토리 무시
  > /*/*/
  > !/*/libft/
  > ```

- **.out과 .exe**

  > [[위키백과-a.out]](https://ko.wikipedia.org/wiki/A.out)<br>[[리눅스에서 exe를 만들순 없을까요?]](https://www.hackerschool.org/HS_Boards/zboard.php?id=QNA_linux&page=1&sn1=on&divpage=1&sn=on&ss=off&sc=off&keyword=aaa2f2&select_arrange=hit&desc=desc&no=2992)<br>[[stackoverrun-윈도우에서 a.out 대신 a.exe가 나타나는 이유]](https://stackoverrun.com/ko/q/12978372) <br>[[왜 gcc는 기본이 a.out인가]](https://www.codentalks.com/t/topic/2412)<br>

- **버퍼 오버플로우**

  > [[버퍼 오버플로우-왕기초편]](https://www.hackerschool.org/Sub_Html/HS_University/BOF/essential/PDF_Files/14.pdf)<br>

* **Makefile**

  > [[Makefile 오류원인]](http://doc.kldp.org/KoreanDoc/html/GNU-Make/GNU-Make-8.html)

* **github 충돌(conflict)**

  > [[충돌때 할만한것들]](https://cerulean85.tistory.com/112)