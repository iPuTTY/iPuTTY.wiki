# The base of iPuTTY repository

현재의 repository는 putty 0.68 을 base로 하여, iputty 0.63의 기능을 이전하였습니다.

과거의 repository는 다음에서 확인할 수 있습니다.

### 1. Bitbucket

 * 20012 ~ 2016년 까지 운영
 * https://bitbucket.org/daybreaker/iputty
 * iPuTTY 0.62 ~ 0.63 까지 release
 * mirror repository : https://github.com/iPuTTY/iPuTTY-Bitbuck

### 2. KLDP.net

 * 20003 ~ 2012년 까지 운영
 * http://kldp.net/projects/iputty/
 * iPuTTY 0.53b.h3 ~ 0.60h 까지 release
 * mirror repository : https://github.com/iPuTTY/iPuTTY-KLDP.net

# Repository Structure of iPuTTY

***iPuTTY*** 의 repository는 4개의 기본 branch를 유지 합니다.

공식 Repository 에는 임의의 branch를 생성하지 않도록 합니다. 각자의 계정에 fork 하여 작업을 한 후에, ```Pull Request``` 를 하도록 합니다.

## 1. upstream-release branch

***PuTTY*** 원본 branch 입니다. ***iPuTTY*** 에 ***PuTTY*** 의 upstream을 merge 하기 위하여 유지 합니다.

***upstream-release*** 는 ***PuTTY*** repository의 버전별 ***tag*** 를 merge 하여 유지 합니다.

 * ***Repository*** 초기화
    ```
    [user@host proj]$ mkdir iPuTTY
    [user@host proj]$ cd iPuTTY
    [user@host iPuTTY]$ git init
    [user@host iPuTTY]$ git remote add upstream https://git.tartarus.org/simon/putty.git
    [user@host iPuTTY]$ git fetch upstream
    [user@host iPuTTY]$ git checkout 0.68 -b master
    [user@host iPuTTY]$ git branch upstream-release
    [user@host iPuTTY]$ git tag -a u0.68i
    [user@host iPuTTY]$ git checkout master
    [user@host iPuTTY]$ git remote add origin git@github.com:iPuTTY/iPuTTY.git
    [user@host iPuTTY]$ git push -u origin master
    [user@host iPuTTY]$ git checkout upstream-release
    [user@host iPuTTY]$ git push -u origin upstream-release
    [user@host iPuTTY]$ git push -u origin u0.68i
    ```
 * ***upstream-release*** 업데이트  
   upstream release는 ***PuTTY*** repository의 버전별 ***tag*** 를 이용합니다. ***PuTTY*** 의 master branch를 merge 하지 않아야 합니다.
    ```
    [user@host iPuTTY]$ git remote -v
    origin  git@github.com:iPuTTY/iPuTTY.git (fetch)
    origin  git@github.com:iPuTTY/iPuTTY.git (push)
    upstream        https://git.tartarus.org/simon/putty.git (fetch)
    upstream        https://git.tartarus.org/simon/putty.git (push)
    [user@host iPuTTY]$ git fetch upstream
    [user@host iPuTTY]$ git checkout upstream-release
    [user@host iPuTTY]$ git merge 0.69
    [user@host iPuTTY]$ git tag -a u0.69i
    [user@host iPuTTY]$ git push -u origin upstream-release
    [user@host iPuTTY]$ git push origin u0.69i
    [user@host iPuTTY]$ git checkout master
    [user@host iPuTTY]$ git merge upstream-release
    ```

## 2. master branch

***Cygterm*** backend 기능과 ```한글 UI``` 가 적용되지 않은 original ***iPuTTY*** 의 코드를 유지 합니다.

모든 개발은 ***master*** branch에서 한 후에, ***cygterm*** branch > ***localization*** branch 순으로 merge를 하도록 합니다. ***master*** branch를 ***localization*** branch에서 직접 merge 하지 마십시오.

## 3. cygterm branch

***Cygterm*** backend가 적용된 branch 입니다. ***Cygterm*** 과 관련된 개발만 이 branch에서 적용 됩니다.
***cygterm*** branch에서 작업을 하기 전, 반드시 ***master*** branch의 변경 사항을 확인해야 합니다.
  ```
  [user@host iPuTTY]$ git merge master
  ```

이 branch는 ***iPuTTY*** 의 ```영문 UI``` 버전을 release 하는데 사용 됩니다.


## 4. localization branch

***cygterm*** branch의 localization branch 입니다. 한글 번역 관련 개발만 이 branch에서 적용 됩니다.
***localization*** branch에서 작업을 하기 전, 반드시 ***cygterm*** branch의 변경 사항을 확인해야 합니다.
  ```
  [user@host iPuTTY]$ git merge cygterm
  ```
이 branch는 ***iPuTTY*** 의 ```한글 UI``` 버전을 release 하는데 사용 됩니다.