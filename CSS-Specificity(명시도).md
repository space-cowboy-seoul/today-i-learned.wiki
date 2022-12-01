https://www.w3.org/TR/selectors/#specificity-rules                        

### 명시도 규칙 4가지
명시도는 쉼표로 구분된 4자리로 표현
* 첫번째 자리: 인라인 요소 (1,0,0,0)
* 두번째 자리: Id (0,1,0,0)
* 세번째 자리: 클래스, 가상클래스, 속성 (0,0,1,0)
* 네번째 자리: 요소 (0,0,0,1)




Examples:
*  `*`             /* a=0 b=0 c=0 */
* LI              /* a=0 b=0 c=1 */
* UL LI           /* a=0 b=0 c=2 */
* UL OL+LI        /* a=0 b=0 c=3 */
* H1 + *[REL=up]  /* a=0 b=1 c=1 */
* UL OL LI.red    /* a=0 b=1 c=3 */
* LI.red.level    /* a=0 b=2 c=1 */
* #x34y           /* a=1 b=0 c=0 */
* #s12:not(FOO)   /* a=1 b=0 c=1 */
* .foo :is(.bar, #baz)  /* a=1 b=1 c=0 */