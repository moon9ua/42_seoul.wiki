# libft: 기록

## 20.02.24

* strlcat 등의 함수가 작동하지 않아, bsd 라이브러리를 다운.
  1. sudo apt install libbsd-dev로 다운.
  2. 헤더를 <bsd/string.h>로 바꿔줌.
  3. gcc에 -lbsd 옵션 추가.
* mem으로 시작하는 함수들의 기능을 살펴보고 구현해봄.
  [[strncmp와 memcmp]](https://kldp.org/node/29) [[mem시리즈 구현]](https://aossuper8.tistory.com/38)
* 원래 manual을 잘 안봤었는데 자세히 보게 됐다. manual은 환경에 따라 다르게 나오는데, libft의 함수들은 freebsd의 함수들이므로 freebsd의 manual을 참고해야 함. [[manual]](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPagesiPhoneOS/man3/memset.3.html)
* size_t가 unsigned int라고 생각했는데, 정확히는 둘이 같지 않다고 한다.
* isalpha~isdigit 시리즈가 리턴하는 값이 1, 1024, 2048 등 다양함. [[참고]](https://stackoverflow.com/questions/17391875/why-does-isdigit-return-2048-if-true) 그냥 0인지 0이 아닌지만 검사할 것 같다는 생각이 들어, 일단 우분투 환경에서의 리턴 값과 대충 맞췄다. 맥 환경에서는 0, 1로만 나온다는 말이 있긴 함.
* (void *)를 처음 봤음. void는 값이 없다는 뜻으로도 쓰지만, (void *)에서는 형식이 없다는 뜻으로 쓰이는 듯 하다. 그리고 (void *)를 다룰 때, 1바이트씩 수행하기 위해 unsigned char 형태로 바꿔준다는 것을 배웠다. 나는 처음에 char 형태로 작성했었는데, freebsd의 manual에 unsigned char 형태로 변환하라는 내용이 있다고 한다.

## 20.02.25

* 정적라이브러리 만드는 법과 사용하는 법:<br>make로 libft.a를 만든 후, gcc main.c -L ./ -l ft 로 하면 된다. [[참고]](https://yjaeseok.tistory.com/86)
* 테스트 파일을 노가다로 만들었다. 처음에는 ft 함수와 실제 함수의 값을 다 프린트하게 만들었었는데(직접 눈으로 결과값을 비교해야함. 귀찮음.), 나중에는 ft 함수와 실제 값을 비교해서 다르면 오류메세지를 띄우도록 수정하였음. 대부분 ft_strncmp 함수를 이용해서 문자열들을 비교하였고, ft_bzero 같은 함수는 ft_memcmp 함수로 비교하였다. 그런데 아직은 ncmp 함수를 사용할 때 n을 얼마를 줘야할지 잘 모르겠다.

## 20.02.26

* null 포인터와 null 값에 대해 생각해봄. (0과 '\0'?) 문자열의 마지막에는 '\0'을 주지만 배열들의 마지막에는 0을 주는 것이 맞는 것 같다...라고 생각했었는데, 연결리스트를 공부하고오니 더 잘 모르겠다. 우선은 공부 필요성은 알았으니 천천히 공부해보자. [[NULL, NUL, 0, \0 의 차이점]](https://noirstar.tistory.com/16)

* 포인터와 배열에 대해 다시 생각해봄. 배열은 공간을 할당하지만 포인터는 문자열을 가르키고 있는 것이기 때문에, 수정이 불가능.
* ft_split에서 free를 사용하지 않고 있었는데, 슬랙에서 malloc에 실패하면 바로 free를 해주어야 한다는 것을 배웠다. rush01때 배웠었던, free는 안쪽(가로방향?)부터 해줘야 한다는 내용이 생각났다. 용어를 잘 모르겠는데 어쨌거나 문자열 먼저 해주고, 문자열의 포인터 집합을 다음으로 free해줘야 한다.
* free를 해주고 나니 코드가 25줄을 넘어가게 되었고, 코드를 줄이는 것을 시도하게 됨. 반복문 안에서 i++과 같은 것은 다 없애버리게 되었는데, 그럼에도 불구하고 아직 25줄을 넘어서 더 줄여야한다.
* 한편 ft_split에서 멍청한 오류를 저질렀었다. 문자열의 마지막에 '\0'을 주려고 했는데, 그러니까 `ret[i] [wl] = '\0';` 을 했어야 하는데 멍청하게 `ret[i] = '\0';` 을 해주고는 몇시간을 해결 못했다. 그래도 해결해서 다행이고 다시 이런 실수는 잘 안할 것 같다.
* 보너스파트를 손 대기 위해 연결리스트 공부를 시작하였다. [[코딩도장]](https://dojang.io/mod/page/view.php?id=645), [[C언어 자료구조 - 연결리스트]](https://milvus.tistory.com/17) 등을 참고중. 집에 있던 책도 찾았으니 제대로 공부해볼 수 있겠다.
* 원래부터 깃허브의 readme는 어떻게 쓰는건지 궁금했는데, 이번 기회에 마크다운이라는 것을 알게 되었다. 굉장히 유용하게 배워서 써먹을 수 있을 것 같다.

## 20.02.27

* lstnew, lstdelone에 대해 탐구.
  * lstnew: 포인터만 넘겨주는 것이 아니라 값을 복사해야 한다고 생각.
  * lstnew: new->content는 마지막에 '\0'을 붙여주어야 하는지에 대해 고민 중...
  * lstdelone: free(lst)인지 free(lst->content)인지 헷갈리는 중...

* ft_lstadd_back, ft_lstdelone, ft_lstclear, ft_lstiter 함수 작성.
* jtoty libtest 실행해보기.<br>컴파일을 clang으로 하는 프로그램이라, 이걸 gcc로 바꿔서 사용. 덕분에 테스트 프로그램이 어떤 식으로 생겼는지, 그리고 shell 문법(?)에 대해서 대충 살펴볼 수 있었다. 추가적으로 ft_memchr과 ft_split함수를 테스트하는 메인문은 고쳐주어야 해서.. 더 시간을 썼지만 그래도 제대로 된 프로그램은 어떻게 짜는지 살펴볼 수 있었다.
* 틀린 코드 수정.
  * ft_atoi: 공백에 ' ' 뿐만 아니라 '\n' 같은 것도 포함시켜주는 걸로 수정.
  * ft_itoa: 0이 들어가는 경우가 문제여서 수정. 그리고 복잡하게 하지 않고 -2147483648은 예외처리.
  * ft_strtrim: 문자열의 시작 위치와 끝 위치를 기록하는 방식으로 풀었는데, 시작 위치가 잘 기록되지 않았음. 위치 저장 변수의 초기값을 0으로 줘서, 0번째 위치는 기록 못했던게 문제였다. 위치 저장 변수의 초기값을 -1로 주어서 해결함.
  * ft_strncmp: 매개변수 (char *)을 (unsigned char *)로 형변환 해줌. 그렇게 안하면 \0과 \200 등을 비교할 때, 오버플로우(?)가 발생해 크기 비교를 반대로 하게 된다.
  * ft_strlcpy: size = 0 인 경우 예외처리.
  * 나머지 수정 못한 것들은 내일 해보자. 대부분 결과가 NULL과 아무것도 안나올때의 차이인데... 모르겠다. 

## 20.02.28

* 포인터와 배열에 대해 헷갈리던 내용 드디어 정리.<br>**포인터는 어딘가를 가르키고 있어서 수정 불가능, 배열은 가능**한 것으로 알고 있었는데, ft_memmove와 같은 함수를 포인터로 사용하면 어떻게 될지 헷갈렸다. 실험해보니 당연히 오류. 따라서 ft_memmove와 같은 함수는 애초에 **사용할 때 dest를 배열로 만들어줘야** 한다. 즉, 수정 가능한 값이 전달되었다는 가정하에 함수를 구현하는 것이다.<br>

  ```c
  // 헷갈리는 내용 테스트
  int main()
  {
    char *src = "hello";
    char dest[20] = "moonghwha";
    // char *dest = "moonguwha"; // 이걸로 하면 seg 오류.
    ft_memmove(dest, src, 7);
    printf("%s\n", dest);
  }
  ```

* ft_lstnew<br>원래는 문제에 content의 값으로 초기화해야한다는 말을, 값을 직접 복사해야한다는 뜻으로 이해했었다. 그렇지만 처음 코드는 오류가 발생하였다. 원인을 정확히는 파악 못했지만, 추측하기로는 content가 (char *) 형태일 경우, 널문자 전까지만 복사하므로 널문자가 들어가지 않는 문제점이 있다고 생각했다. 어쨌거나 수정.

  ```c
  t_list	*ft_lstnew(void *content)
  {
  	int		size;
  	t_list	*new;
  
  	size = content_size(content);
  	new = (t_list *)malloc(sizeof(t_list));
  	if (new == NULL)
  		return (NULL);
  	if (content == NULL)
  		new->content = NULL;
  	// else
  	// {
  	// 	new->content = malloc(size);
  	// 	if (new->content == NULL)
  	// 		return (NULL);
  	// 	ft_memmove(new->content, content, size);
  	// } // 수정 전
  	new->content = content; // 수정 후
  	new->next = NULL;
  	return (new);
  }
  ```

* ft_memchr<br>수정 전에는 int형 배열을 s로 주면 작동하지 않았다. 아직 모르는 내용이므로 **공부 필요**

  ```c
  void	*ft_memchr(const void *s, int c, size_t n)
  {
  	unsigned char	*ret;
  	size_t			i;
  	
  	ret = (unsigned char *)s;
  	i = 0;
  	while (i < n)
  	{
          // if (ret[i] == c) // 수정 전
  		if (ret[i] == (unsigned char)c) // 수정 후
  			return ((void *)&ret[i]);
  		i++;
  	}
  	return (0);
  }
  ```

* ft_strnstr<br>

  ```c
  char	*ft_strnstr(const char *big, const char *little, size_t len)
  {
  	size_t	little_size;
  	size_t	i;
  	size_t	j;
  
  	little_size = ft_strlen(little);
  	if (little_size > len)
  		return (0);
  	if (little_size == 0) // 추가
  		return ((char *)big);
  	i = 0;
  	while (i < len)
  	{
  		j = 0;
  		if (little[j] == big[i])
  			while (j < little_size && j + i < len)
  			{
  				if (little[j] != big[i + j])
  					break;
  				if (little[j] == big[i + j])
  					j++;
  				if (j == little_size)
  					return ((char *)&big[i]);
  			}
  		i++;
  	}
  	return (0);
  }
  ```

* ft_strchr<br>**null 포인터와 '\0'을 가르키고 있는 포인터는 다른 것인가...?** []가 뭔지를 모르겠다. 이 부분 **공부 필요**

  ```c
  int main()
  {
  	char a1[7] = "bonjour";
  	char a2[7] = "bonjour";
  	char c = '\0'; // int c = 0; 과 같다
  	char *my = ft_strchr(a1, c);
  	char *real = strchr(a1, c);
  
  	printf("[%s]\n", my); // 수정 전에는 seg fault
  	printf("[%s]\n", real); // []
  } /* 원래 strchr에서는 c가 a에 존재하지 않으면 null 포인터를 반환하므로 프린트하면 seg 오류가 뜬다.
  그런데 c='\0'일 경우에는 특이하게 []가 출력된다. 따라서 다음과 같이 코드를 수정하였다. */
  
  char	*ft_strchr(const char *s, int c)
  {
  	while (*s)
  	{
  		if (*s == c)
  			return ((char *)s);
  		s++;
  	}
  	if (c == 0) // 추가
  		return ((char *)s);
  	return (0);
  }
  ```

* ft_strrchr<br>포인터인 ret에 아무것도 주지 않은 채 return(ret)을 하면, null 포인터로 반환되는 것인가..? 포인터에 아무 값이 들어가지 않은게 null 포인터인가? 초기화를 안했는데 오류가 안나는 것도 이상하다.<br>그래서 실험해보았는데, **조건문 안에서라도 초기화를 해주면 우선 오류는 안난다.** 조건을 만족하지 못해 **ret 에 아무것도 들어가지 않으면, ret은 null 포인터와 같은 것** 같다. **공부 필요**

  ```c
  char	*ft_strrchr(const char *s, int c)
  {
  	char	*ret;
  
  	while (*s)
  	{
  		if (*s == c)
  			ret = (char *)s;
  		s++;
  	}
  	if (c == 0) // 추가
  		return ((char *)s);
  	return (ret);
  }
  ```

* ft_lstsize<br>

  ```c
  int		ft_lstsize(t_list *lst)
  {
  	int		count;
  	t_list	*curr;
  
  	count = 0;
      // curr = lst->next;
  	curr = lst; // 수정
  	while (curr != NULL)
  	{
          count++;
  		curr = curr->next; // count++이 아래에 있어도 되는 듯.
  	}
  	return (count);
  }
  ```

* ft_lstlast<br>

  ```c
  t_list	*ft_lstlast(t_list *lst)
  {
  	t_list	*curr;
  
  	if (lst == NULL) // 추가
  		return (NULL);
     	// curr = lst->next
  	curr = lst; // 수정
      // while (curr != NULL)
  	while (curr->next != NULL) // 수정
  		curr = curr->next;
  	return (curr);
  }
  ```

* ft_lstadd_back<br>

  ```c
  void	ft_lstadd_back(t_list **lst, t_list *new)
  {
  	t_list *curr;
  
  	if (*lst == NULL) // 추가
  	{
  		*lst = new;
  		return ;
  	}
  	curr = *lst;
  	while (curr->next != NULL)
  		curr = curr->next;
  	curr->next = new;
      // new->next = NULL // 삭제
  }
  ```

