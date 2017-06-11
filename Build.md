## 1. Windwos

### Microsoft Visual Studio over 2012

1. source top 디렉토리에서 ***cygwin*** 또는 [window](http://advent.perl.kr/2010/2010-12-01.html)용 ***perl*** 을 이용하여 ```mkfiles.pl``` 을 실행 합니다.

2. ```mkfiles.pl``` 을 실행하면, ***windows*** 디렉토리에, VS2012, VS2015, VS2017 이라는 VS project 디렉토리가 생성이 됩니다. 이 프로젝트를 이용하여 빌드할 수 있습니다.

3. Visual Studio 에서 ```iPuTTY\windows\{VS2012,VS2015,VS2017}\putty.sln``` 프로젝트를 로드 합니다.


## 2. Unix / Mac / Cygwin

공식적으로 아직 지원하지 않습니다. 경우에 따라서 빌드가 되지 않을 수도 있습니다.

먼저, Makefile을 생성하기 위해 소스 top 디렉토리에서 ```mkfiles.pl``` 을 실행 합니다.

```bash
[root@host iPuTTY]$ ./mkfiles.pl
```

모든 프로그램을 빌드하기 위해서는 다음의 명령을 이용 합니다.

```basb
[user@host iPuTTY]$ make -C unix -f Makefile.gtk
```

gtk 와 상관이 없는 command line command 만 빌드 하려면 다음과 같이 하십시오.

```bash
[root@host iPuTTY]$ make -c unix -f Makefile.ux
```

Unix 코드는 iconv library를 필요로 합니다. ***glibc*** 에서 기본으로 지원을 하는 Linux 외의 다른 OS(`OS X` 또는 `Cygwin`, `FreeBSD` 등)의 경우에는 ***iconv*** library를 link 해 주어야 합니다.

```bash
[root@host iPuTTY]$ LDFLAGS="-liconv" make -c unix -f Makefile.gtk
```

만약, ***localization*** branch를 빌드 할 경우, UTF-8 locale을 사용한다면 ```config.c, sercfg.c, pscp.c, psftp.c``` 4개의 파일의 문자셋을 ```utf-8``` 로 변경해야 합니다.

windows는 ```CP949``` 문자셋을 사용하기 때문에, ***localization*** branch의 파일들은 ```CP949```로 저장이 되어 있습니다. 그러므로 ```UTF-8``` UI를 사용하기 위해서는 한글 메시지들을 ```UTF-8```로 변경해 줘야 합니다.

build 전에 ***source top directory*** 에서 다음의 작업이 필요 합니다.

```bash
[root@host iPuTTY]$ for s in config sercfg pscp psftp; do \
    iconv -f cp949 -t utf-8 ${s}.c > ${s}.c.utfu; \
    mv -f ${s}.c.utf8 ${s}.c; \
done
```

또는 ***Vim*** 을 이용하여 ```config.c, sercfg.c, pscp.c, psftp.c``` 4개의 파일의 문자셋을 ```utf-8``` 로 변경 하십시오.

```vim
:set fileencoding=utf8
```