# etc: 기록

- 내 환경(우분투?)에서는 sh를 그냥 실행시키면 \n같은 문자가 제대로 작동하지 않는다. 따라서 `shopt -s xpg_echo`을 해준 뒤, `. mysh.sh`와 같은 형태로 실행시켜야 하는 듯 하다. [[참고\]](https://superuser.com/questions/256465/echo-newline-character-not-working-in-bash)

- **.gitignore**

  >  repository 내의 루트 디렉토리에서만 유효한 듯 하다. 따라서 폴더별 사용은 `get_next_line/디렉토리/`, `libft/파일명` 식으로 한다. [[참고\]](https://nesoy.github.io/articles/2017-01/Git-Ignore)

  > 모든 하위 디렉토리를 무시하고 싶으면, `get_next_line/*/`와 같이 한다. 그러나 libft를 제외한 모든 하위 디렉토리를 무시하는 법을 모르겠다. 알게 된다면, `*/*/`를 이용해서 한번에 해줄 수 있을 것 같은데...

