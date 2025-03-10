<html>
<body>
<!--StartFragment--><html><head></head><body><p>C 언어의 핵심 문법을 정리해줄게.</p>
<hr>
<h2><strong>1. 기본 문법</strong></h2>
<h3><strong>1.1. 프로그램 구조</strong></h3>
<pre><code class="language-c">#include &lt;stdio.h&gt;  // 표준 입출력 라이브러리 포함

int main() {        // main 함수 시작
    printf("Hello, World!\n");  // 출력 함수
    return 0;       // 프로그램 종료
}
</code></pre>
<hr>
<h2><strong>2. 변수와 데이터 타입</strong></h2>
<h3><strong>2.1. 기본 데이터 타입</strong></h3>

타입 | 크기 | 설명
-- | -- | --
char | 1 byte | 문자 (ASCII)
int | 4 byte | 정수
float | 4 byte | 실수 (단정도)
double | 8 byte | 실수 (배정도)


<pre><code class="language-c">int a = 10;
float b = 3.14;
char c = 'A';
double d = 3.141592;
</code></pre>
<h3><strong>2.2. 형 변환 (Type Casting)</strong></h3>
<pre><code class="language-c">int a = 10;
double b = (double)a;  // 정수를 실수로 변환
</code></pre>
<hr>
<h2><strong>3. 연산자</strong></h2>
<h3><strong>3.1. 산술 연산자</strong></h3>
<p><code inline="">+, -, *, /, % (나머지)</code></p>
<pre><code class="language-c">int a = 10, b = 3;
printf("%d\n", a + b);  // 13
printf("%d\n", a % b);  // 1
</code></pre>
<h3><strong>3.2. 비교 연산자</strong></h3>
<p><code inline="">==, !=, &gt;, &lt;, &gt;=, &lt;=</code></p>
<pre><code class="language-c">if (a &gt; b) {
    printf("a가 b보다 크다\n");
}
</code></pre>
<h3><strong>3.3. 논리 연산자</strong></h3>
<p><code inline="">&amp;&amp; (AND), || (OR), ! (NOT)</code></p>
<pre><code class="language-c">if (a &gt; 5 &amp;&amp; b &lt; 5) {
    printf("조건 만족\n");
}
</code></pre>
<hr>
<h2><strong>4. 제어문 (조건문 &amp; 반복문)</strong></h2>
<h3><strong>4.1. 조건문 (if, switch)</strong></h3>
<pre><code class="language-c">if (a &gt; 0) {
    printf("양수입니다.\n");
} else {
    printf("음수입니다.\n");
}

switch (a) {
    case 1:
        printf("a는 1\n");
        break;
    case 2:
        printf("a는 2\n");
        break;
    default:
        printf("a는 다른 값\n");
}
</code></pre>
<h3><strong>4.2. 반복문 (for, while, do-while)</strong></h3>
<pre><code class="language-c">for (int i = 0; i &lt; 5; i++) {
    printf("%d\n", i);
}

int i = 0;
while (i &lt; 5) {
    printf("%d\n", i);
    i++;
}

do {
    printf("무조건 1번 실행\n");
} while (i &lt; 5);
</code></pre>
<hr>
<h2><strong>5. 함수</strong></h2>
<pre><code class="language-c">#include &lt;stdio.h&gt;

int add(int x, int y) {  // 함수 선언 및 정의
    return x + y;
}

int main() {
    int result = add(3, 5);
    printf("결과: %d\n", result);
    return 0;
}
</code></pre>
<hr>
<h2><strong>6. 배열과 포인터</strong></h2>
<h3><strong>6.1. 배열</strong></h3>
<pre><code class="language-c">int arr[5] = {1, 2, 3, 4, 5};
printf("%d\n", arr[0]);  // 1
</code></pre>
<h3><strong>6.2. 포인터</strong></h3>
<pre><code class="language-c">int a = 10;
int *p = &amp;a;  // a의 주소를 저장
printf("%d\n", *p);  // 10 (역참조)
</code></pre>
<hr>
<h2><strong>7. 문자열</strong></h2>
<pre><code class="language-c">char str[] = "Hello";
printf("%s\n", str);
</code></pre>
<hr>
<h2><strong>8. 구조체 (struct)</strong></h2>
<pre><code class="language-c">struct Student {
    char name[20];
    int age;
};

struct Student s1 = {"Kim", 20};
printf("%s %d\n", s1.name, s1.age);
</code></pre>
<hr>
<p>이 정도면 C 언어의 핵심 문법을 빠르게 익힐 수 있을 거야! 필요한 부분 있으면 더 설명해줄게 😊</p></body></html><!--EndFragment-->
</body>
</html>