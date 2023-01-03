일반적인 Loop 구문

let arr = [2,3,4,5,6,8,9]
let even = []

for (var i = 0; i < arr.length; i++) {
    if (arr[i] % 2 === 0) {
        even.push(arr[i])
    }
} 

arr.forEach(function(n) {
    if (n % 2 === 0) {
       even.push(n)
   }
})

arr.forEach( (n) => { if (n % 2 === 0) even.push(n) })

console.log(even)  // [2,4,6,8]

Map() 요소를 일괄적으로 변경
2씩 곱하기
arr.map((v) => v*2)

filter() 조건에 맞는 요소를 배열로 반환
arr.filter((v) => (v > 5))

reduce 
let arr = [2,3,4,5,6,8,9]
let sum = arr.reduce((pre, val) => pre + val)

arr.reduce((pre, val) => {
    pre.push(val*2)
    return pre
}, [])

arr.reduce((pre, val) => {
    if (val > 5) {
        pre.push(val);
    }
    return pre;
},[])



const students = [
  { name: 'Quincy', grade: 96 },
  { name: 'Jason', grade: 84 },
  { name: 'Alexis', grade: 100 },
  { name: 'Sam', grade: 65 },
  { name: 'Katie', grade: 90 }
];

const studentGrades = students.filter(student => student.grade >= 90);
return studentGrades; // [ { name: 'Quincy', grade: 96 }, { name: 'Alexis', grade: 100 }, { name: 'Katie', grade: 90 } ]

https://www.w3schools.com/js/js_es5.asp                    
https://velog.io/@decody/map-%EC%A0%95%EB%A6%AC      
https://www.freecodecamp.org/news/javascript-map-reduce-and-filter-explained-with-examples/                                         
