Release 를 위한 ***TAG*** 이름 규칙

```upstream-release``` branch를 유지하기 위하여 ```PuTTY```의 tag와 구분이 되어야 하기 때문에 ```BRANCH_CODE|VERSION|i``` 의 형태를 사용 합니다.

 * master barnch : ```v0.69i```
 * cygterm branch : ```c0.69i```  
   ```cygterm``` branch는 c0.69i 이후로, 현재는 master branch와 병합되어 제거 되었습니다.
 * localization branch : ```l0.69i```
 * upstream branch : ```u0.69i```

Release 외의 tag name은 임의로 만들지 않습니다. 모든 작업은 자신의 계정에서 fork 하여 작업하시기 바랍니다.