기본적으로 원할한 upstream merge를 위해서 기존 ***PuTTY*** 의 규칙을 따릅니다. 소스 파일의 indent를 마음대로 변경하지 마십시오.

## VIM

***Vim*** 사용자의 경우에는 아래의 설정을 이용할 수 있습니다.
```vim
:set ts=8 sts=4 sw=4 noet cino=\=2\:2(0u0
```

또는, 소스 파일의 가장 하단에 다음의 코드를 삽입해 놓으면 됩니다.
```c
// vim: ts=8 sts=4 sw=4 noet cino=\=2\:2(0u0
```

## Visual Studio

아시는 분 알려 주십시오.