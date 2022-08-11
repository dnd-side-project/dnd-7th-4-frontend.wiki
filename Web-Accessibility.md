# ✨ 웹 접근성의 필요성
웹사이트에서 제공하는 정보를 차별 및 제한 없이 모든 사람이 동등하게 이용할 수 있도록 보장하는 것이 웹 접근성이다.<br>
웹의 힘은 보편성에 있으며 장애에 관계없이 모두가 접근할 수 있어야 한다.<br>
여기서 장애란 웹 액세스에 영향을 미치는 모든 장애를 말하며 대표적으로 청각, 언어, 시각, 신경, 인지, 뇌 병변이 있다.<br>
또한 스마트 워치, 태블릿 등 다른 장치를 사용하거나 노화로 인한 저시력, 오디오를 들을 수 없는 제한적 상황, 주로 사용하는 팔이 부러지거나 시력 교정술을 받아 눈을 뜰수 없는 일시적 상황 등도 접근성에 장애가 있다고 본다. <br>
접근성이 다양한 상황 속에서 어떻게 도움이 되는지는 [WAI에서 제공하는 영상](https://youtu.be/3f31oufqFSM), [네이버에서 제공하는 체험](https://nax.naver.com/index)을 통해 확인할 수 있다. 
<br>
<br>

# 📝 웹 접근성 가이드
> **웹 표준을 준수하면 웹 접근성이 향상됩니다.** <br>
**웹 표준을 준수하는 방법 이외에 웹 접근성을 향상시킬 수 있는 다양한 지침들이 있지만 현시점에서 고려해 볼 수 있는 것들만 정리했습니다.**<br>
**더 많은 정보를 알고 싶다면 제일 하단에 있는 출처를 참고해 주세요.**<br>
<br>

## 대체 텍스트 제공

### alt 속성

- `<img>, <input type="image">, <area>`의 `alt` 속성을 활용하여 적절한 대체 텍스트를 제공한다.
- `alt` 속성을 아예 사용하지 않으면 스크린리더는 `src`의 파일명을 읽는다. 사용자는 파일명만으로 이미지 정보를 인지할 수 없기 때문에 반드시 `alt`를 사용하여 정확한 정보를 제공한다.
- 정보를 담고 있는 이미지인 경우 `alt`값에 해당 정보를 제공하고 그렇지 않은 경우에는 `alt`값을 비워둔다.
    
    ```html
    // bad - alt 속성을 아예 제공하지 않음
    <img src="naverlogo.png">
    
    // bad - 중요한 정보임에도 alt값을 비워둠
    <img src="naverlogo.png" alt="">
    
    // good - 로고 이미지의 정보를 alt 값에 입력함
    <img src="naverlogo.png" alt="네이버">
    ```
    

- **alt에 값이 있는 경우**
    - 정보를 담고 있는 이미지인 경우 `alt`값에 해당 정보를 간단 명료하게 제공한다.

        ![네이버 뉴스스탠드 캡쳐](https://user-images.githubusercontent.com/89337955/184092561-9e7ba1ec-12f6-48bc-8161-7f7b3b6ba788.png)

        ```html
        <a href="https://newsstand.naver.com">
          <img src="logo/011.png" alt="mbc">
        </a>
        ```
      <br>  
    
    - 이미지에 중요한 정보가 있을 경우 alt값에 빠짐없이 입력한다.
        
        ![네이버 쇼핑 이미지 캡쳐](https://user-images.githubusercontent.com/89337955/184092935-f758a59b-f2f6-49a5-83ae-b8ea5f929f49.png)
        
        ```html
        <img src="f0228.png" alt="SBA와 함께하는 SEOUL SHOP 라이브 커머스도 서울산업진흥원과 함께!">
        ```
      <br>  
    
    - 그래픽 문자는 대체 텍스트를 제공해야 목적에 맞게 활용할 수 있다.
        
        ![미안해하는 브라운](https://user-images.githubusercontent.com/89337955/184093167-e4270580-07ef-4028-ae22-88108807a0d3.png)
        
        ```html
        // bad
        <img src="brown_img_5.gif" alt="gif">
        <img src="brown_img_5.gif" alt="움직이는 이미지">
        
        // good
        <img src="brown_img_5.gif" alt="미안해하는 브라운">
        ```        
<br>

- **alt 값을 비워두는 경우**
    - 단순히 배경 이미지나 장식, 꾸밈 요소로 사용된 이미지의 경우 스크린리더가 읽을 필요가 없으니 alt 값을 비워둔다.
        
        ![아무 정보가 없는 배경 이미지](https://user-images.githubusercontent.com/89337955/184093404-3a3f982a-25ff-44cb-84e3-496830829777.png)
        
        ```html
        <img src="background.png" alt="">
        ```
        
        ```
        📢 단순히 배경 이미지나 꾸밈 요소로 이미지가 필요한 경우에는 `img`태그를 사용하기보다는 가상 요소나 `background-image` 속성을 사용한다.
        ```
      <br>  
    
    - 이미지에 대한 정보가 다른 태그에서 제공되고 있는 경우 `alt` 값을 비워서 중복 제공을 방지한다.
        
        ![네이버 동영상 썸네일](https://user-images.githubusercontent.com/89337955/184094609-99f0a1cf-f58f-48d8-ab0c-beadea525f33.png)
        
        ```html
        <a href="https://tv.naver.com">
          <ul>
            <li><img src="nf460.png" alt=""></li>
            <li>TV 드라마</li>
            <li>[예고] 연애 총량의 법칙..?(이게 무슨 일이야?)ㅣ이상한 변호사 우영우 ENA 220810</li>
          </ul>
        </a>
        ```
<br>
<br>

### **IR 기법** (Image Replacement)

- 이미지의 대체 텍스트를 제공하면서 화면에서는 숨김 처리하는 CSS 기법이다.
- 이미지뿐만 아니라 다른 요소에도 적용할 수 있다.
- 대체 텍스트가 너무 길거나 중요한 정보가 담긴 아이콘을 사용하는 경우 등에 이용한다.
- sr-only (screen-only) 클래스에 아래와 같은 속성을 지정해두고 필요한 곳에 사용한다.
    - sr-only는 부트스트랩에서 사용하는 용어이다.
    - 아래 속성은 네이버에서 사용한다.
    
    ```css
    .sr-only {
    	position: absolute;
    	clip: rect(0 0 0 0);
    	width: 1px;
    	height: 1px;
    	margin: -1px;
    	overflow: hidden;
    }
    ```
    

- **예시**
    - **아이콘에 대한 대체 텍스트**
        
        ![네이버 블로그 게시물 썸네일](https://user-images.githubusercontent.com/89337955/184094824-6d373203-336f-44a3-98cb-1b2ed3d51e04.png)
        
        ```html
        <i class="icon_more">
          <span class="sr-only">글 썸네일 펼치기</span>
        </i>
        ```
        
        ![네이버 홈화면 컨텐츠 캡쳐](https://user-images.githubusercontent.com/89337955/184094896-601ab72a-3e28-4e84-8225-d6a925a85b17.png)
        
        ```html
        <button>
          <span class="sr-only">새로운 글 더보기</span> 
        </button>
        ```
        
        ![네이버 오늘 읽을만한 글 탭메뉴 캡쳐](https://user-images.githubusercontent.com/89337955/184094990-0391c653-4ba1-417b-b281-5d7659659c44.png)
        
        ```html
        <i class="ico_btn">
          <span class="sr-only">다음</span>
        </i>
        ```
        
        ![네이버 날씨 예보 캡쳐](https://user-images.githubusercontent.com/89337955/184096638-6ae191a8-f497-4376-96bb-b8e379416173.png)
        
        ```html
        <i class="ico_wt7">
          <span class="sr-only">흐림</span>
        </i>
        ```
        
        ![네이버 날씨 예보 캡쳐](https://user-images.githubusercontent.com/89337955/184096697-855ad736-8de6-4c4a-92d7-b5ce8e75dc5a.png)
        
        ```html
        <span class="temperature down">0.1° 
          <span class="sr-only">낮아요</span> 
        </span>
        ```
    <br>
    
    - **디자인(색상, 크기 등)으로 구분된 정보에 대한 대체 텍스트**
        
        ![네이버 날씨 예보 캡쳐](https://user-images.githubusercontent.com/89337955/184096772-c42e10a9-0fc6-463c-9de8-edf01812e03c.png)
        
        ```html
        <span class="lowest">
          <span class="sr-only">최저기온</span>26°
        </span>
        ```
     <br>   
    
    - **input 태그에 대한 대체 텍스트**
        
        ```html
        <form action="#none" method="get" class="search-form">
          <input type="text" id="search">
          <label for="search" class="sr-only">검색창</label>
          <button type="submit">SEARCH</button>
        </form>
        ```
     <br>   
    
    - **컨텐츠 구별을 위한 대체 텍스트**
        
        ![카카오 홈페이지와 해당 페이지에 사용된 헤딩태그](https://user-images.githubusercontent.com/89337955/184097032-0707d03a-a5ac-4443-9660-7efe99de2a8c.png)

        
        ```html
        <header>
          <div>
            <h1 class="sr-only">KaKao</h1>
          </div>
       	  <nav>
            <h2 class="sr-only">메인메뉴</h2>
          </nav>
        </header>
        <main>
          <section>
            <h2 class="sr-only">홈 본문</h2>
          </section>
        </main>
        <footer>
          <section>
            <h2 class="sr-only">하단 메뉴</h2>
          </section>
          <section>
            <h2 class="sr-only">서비스 이용정보</h2>
          </section>
        </footer>
        ```
<br>
<br>

## 컨텐츠의 선형 구조

사용자가 웹페이지를 구성하는 모든 컨텐츠를 이해할 수 있도록 논리적인 순서로 마크업한다. <br>
예를 들어 아래와 같은 정보를 `27도-흐림-내일` 순으로 읽는 것보다 `내일-흐림-27도` 순으로 읽는 것이 정보의 흐름을 정확히 이해할 수 있다. 

![네이버 시간별 날씨 캡쳐](https://user-images.githubusercontent.com/89337955/184097403-3f38dc8c-1c03-4978-ba0a-ffc3453e6fcc.png)
<br>
<br>

아래 내용도 `더보기-글제목`보다는 `글제목-더보기` 순서로 마크업해야 흐름이 논리적이다. 
![네이버 블로그 글목록 캡쳐](https://user-images.githubusercontent.com/89337955/184099534-a4534676-1734-400b-8464-cf9eefb177aa.png)
<br>
<br>

# 🔗 출처
[네이버 접근성 가이드](https://accessibility.naver.com/accessibility)

[WAI](https://www.w3.org/WAI/fundamentals/accessibility-intro/ko)

[널리 접근성 가이드](https://nuli.navercorp.com/guideline/s01/g01)