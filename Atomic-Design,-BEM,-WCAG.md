



### Atomic Design

* Atoms (원자) : 더 이상 쪼갤 수 없는 디자인의 최소 단위
* Molecules (분자) : Atoms를 모아서 만들어지며, 최소 한 가지 기능을 수행
* Organisms (유기체) : Molecules + Atoms로 구성하며, 사용자에게 의미 있는 역할이 존재하는 단위
* Templates (템플릿) : 아직 데이터가 연결되어 있지 않는 최종 레이아웃의 형태로 여러 개의 Organisms으로 구성
* Pages (페이지) : Template에 실제 data가 결합되어 사용자에게 전달되는 최종 디자인 형태

### BEM

* BEM은 목적 또는 기능을 전달한다.
* BEM은 구성 요소의 구조를 전달한다.
* BEM은 선택자 특이성을 항상 낮은 수준으로 유지한다. 

1. 블록(Block) : 구성 요소의 가장 바깥쪽 상위 요소를 블록으로 정의한다.
2. 요소(Element) : 구성 요소 안쪽에는 하나 또는 그 이상의 요소가 있을 수 있다.
3. 변경자(Modifier) : 블록 또는 요소는 변경자를 이용하여 변형을 표시할 수 있다.     
      

> .block__element--modifier  /* 이중 밑줄과 이중 하이픈을 사용 */

     

### WCAG
* WCAG(Web Content Accessibility Guide) 2.1은 웹 콘텐츠를 보다 더 접근 가능하게 만들기 위한 광범위한 권장표준을 포함하고 있음.


### 참고 사이트

Atomic Design                  
https://yozm.wishket.com/magazine/detail/1531/                  

BEM              
https://naradesign.github.io/bem-by-example.html               
https://css-tricks.com/bem-101/                  

WCAG                 
http://www.kwacc.or.kr/WAI/wcag21/                                       
https://github.com/naradesign/naradesign.github.io/blob/main/wcag-2.0-korean-translation.md                