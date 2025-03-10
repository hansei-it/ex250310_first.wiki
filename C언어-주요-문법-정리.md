<html>
<body>
<!--StartFragment--><html><head></head><body><p>C 언어의 주요 문법을 핵심 개념별로 정리해 줄게.</p>
<hr>
<h2>1. 기본 문법</h2>
<h3>✅ 프로그램 구조</h3>
<pre><code class="language-c">#include &lt;stdio.h&gt;  // 표준 입출력 라이브러리

int main() {
    printf("Hello, World!\n");  // 화면에 출력
    return 0;  // 프로그램 종료
}
</code></pre>
<h3>✅ 주석</h3>
<pre><code class="language-c">// 한 줄 주석

/*
여러 줄 주석
*/
</code></pre>
<hr>
<h2>2. 데이터 타입 &amp; 변수</h2>
<h3>✅ 기본 자료형</h3>

자료형 | 크기(Byte) | 설명
-- | -- | --
char | 1 | 문자
int | 4 | 정수
float | 4 | 실수
double | 8 | 정밀 실수


<h3>✅ 연산자 예제</h3>
<pre><code class="language-c">int x = 10, y = 5;
int sum = x + y;  // 15
int isTrue = (x &gt; y) &amp;&amp; (y &gt; 0); // 1 (참)
</code></pre>
<hr>
<h2>4. 제어문</h2>
<h3>✅ 조건문 (<code inline="">if</code>, <code inline="">else if</code>, <code inline="">else</code>)</h3>
<pre><code class="language-c">if (x &gt; 0) {
    printf("x는 양수입니다.\n");
} else if (x == 0) {
    printf("x는 0입니다.\n");
} else {
    printf("x는 음수입니다.\n");
}
</code></pre>
<h3>✅ <code inline="">switch</code> 문</h3>
<pre><code class="language-c">int num = 2;

switch (num) {
    case 1:
        printf("1입니다.\n");
        break;
    case 2:
        printf("2입니다.\n");
        break;
    default:
        printf("기타 숫자입니다.\n");
}
</code></pre>
<h3>✅ 반복문 (<code inline="">for</code>, <code inline="">while</code>, <code inline="">do-while</code>)</h3>
<pre><code class="language-c">// for문
for (int i = 0; i &lt; 5; i++) {
    printf("%d ", i);
}

// while문
int i = 0;
while (i &lt; 5) {
    printf("%d ", i);
    i++;
}

// do-while문 (최소 1번 실행 보장)
int j = 0;
do {
    printf("%d ", j);
    j++;
} while (j &lt; 5);
</code></pre>
<h3>✅ <code inline="">break</code> &amp; <code inline="">continue</code></h3>
<pre><code class="language-c">for (int i = 0; i &lt; 5; i++) {
    if (i == 3) break;     // 3에서 반복 종료
    if (i == 1) continue;  // 1 건너뛰기
    printf("%d ", i);
}
</code></pre>
<hr>
<h2>5. 함수</h2>
<h3>✅ 함수 선언 &amp; 호출</h3>
<pre><code class="language-c">#include &lt;stdio.h&gt;

int add(int a, int b); // 함수 선언

int main() {
    int result = add(3, 4);
    printf("결과: %d\n", result);
    return 0;
}

// 함수 정의
int add(int a, int b) {
    return a + b;
}
</code></pre>
<h3>✅ <code inline="">void</code> 함수 (리턴값 없음)</h3>
<pre><code class="language-c">void printMessage() {
    printf("Hello, C!\n");
}
</code></pre>
<hr>
<h2>6. 배열 &amp; 포인터</h2>
<h3>✅ 배열</h3>
<pre><code class="language-c">int arr[5] = {1, 2, 3, 4, 5};
printf("%d", arr[0]);  // 첫 번째 요소 접근
</code></pre>
<h3>✅ 포인터</h3>
<pre><code class="language-c">int num = 10;
int *ptr = &amp;num; // num의 주소 저장

printf("%d\n", *ptr); // 10 (포인터 역참조)
</code></pre>
<h3>✅ 배열과 포인터의 관계</h3>
<pre><code class="language-c">int arr[3] = {1, 2, 3};
int *p = arr; // 배열의 첫 번째 요소 주소 저장

printf("%d\n", *(p + 1)); // 2 (두 번째 요소)
</code></pre>
<hr>
<h2>7. 문자열 (<code inline="">char</code> 배열 &amp; <code inline="">string.h</code>)</h2>
<h3>✅ 문자열 선언</h3>
<pre><code class="language-c">char str1[] = "Hello";
char str2[10] = "World";
</code></pre>
<h3>✅ 문자열 함수 (<code inline="">string.h</code> 필요)</h3>
<pre><code class="language-c">#include &lt;string.h&gt;

char str1[] = "Hello";
char str2[10];

strcpy(str2, str1);  // 문자열 복사
printf("%s", str2);  // Hello
</code></pre>
<hr>
<h2>8. 구조체 &amp; 동적 메모리 할당</h2>
<h3>✅ 구조체 선언 &amp; 사용</h3>
<pre><code class="language-c">struct Person {
    char name[20];
    int age;
};

struct Person p1 = {"Alice", 25};

printf("%s, %d", p1.name, p1.age);
</code></pre>
<h3>✅ 동적 메모리 할당 (<code inline="">malloc</code>, <code inline="">free</code>)</h3>
<pre><code class="language-c">#include &lt;stdlib.h&gt;

int *ptr = (int *)malloc(sizeof(int) * 5); // 정수 5개 할당
free(ptr); // 메모리 해제
</code></pre>
<hr>
<h2>9. 파일 입출력 (<code inline="">stdio.h</code>)</h2>
<h3>✅ 파일 쓰기</h3>
<pre><code class="language-c">FILE *fp = fopen("test.txt", "w");
fprintf(fp, "Hello, File!\n");
fclose(fp);
</code></pre>
<h3>✅ 파일 읽기</h3>
<pre><code class="language-c">FILE *fp = fopen("test.txt", "r");
char buffer[100];
fgets(buffer, 100, fp);
printf("%s", buffer);
fclose(fp);
</code></pre>
<hr>
<p>이 정도면 C 언어의 기본적인 문법을 정리한 거야. 더 궁금한 거 있으면 질문해 줘! 😊</p></body></html><!--EndFragment-->
</body>
</html>