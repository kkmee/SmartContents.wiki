-------- ^(시작하면), *(모든것, 포함되어있으면), $(끝나면) --------<br>
a[href^="라"] { border:1px solid pink; }<br>
a[href*="이코"] { border:1px solid red; }<br>
a[href$="스"] { border:1px solid blue; }<br><br><br>


.unit + li  { border:1px solid blue; } .unit 바로 다음에 있는 li만 선택<br>
.unit ~ li  { border:1px solid red; } .unit 다음에 있는 li를 모두 선택<br>