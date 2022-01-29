mac 기준 android 설정

터미널 / Iterm2 
```
/usr/libexec/java_home -V | grep jdk
```
-> 아무것도 안나오면 자바 다운로드 필요
[자바 1.8 받으로가기](https://www.oracle.com/java/technologies/downloads/#java8-mac)

아래와 같은 문구가 나오면 다음으로 진행
```
Matching Java Virtual Machines (1):
1.8.0_272 (x86_64) "AdoptOpenJDK" - "AdoptOpenJDK 8" /Library/Internet\ Plug-Ins/JavaAppletPlugin.plugin/Contents/Home
```

경로 복사하기 `/Library/Internet\ Plug-Ins/JavaAppletPlugin.plugin/Contents/Home`
폴더 중간에 띄어쓰기가 있다면 `\ `형태로 변경

```
// Users/${유저}/.bash_profile

export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_202.jdk/Contents/Home
export ANDROID_SDK_HOME=$HOME/Library/Android/sdk

export PATH=$PATH:$JAVA_HOME/bin
export PATH=$PATH:$ANDROID_SDK_HOME
export PATH=$PATH:$ANDROID_SDK_HOME/platform-tools
export PATH=$PATH:$ANDROID_SDK_HOME/tools
```
-------------
터미널 종료후 재실행 또는 source ~/.bash_profile
```
echo $ANDROID_SDK_HOME
or
echo $PATH
```
설정한 경로가 잘 출력되면 완료

-----------------

설정을 했는데 반영이 안될경우 zshrc가 실행되어서 bash_profile 접근이 안되는 상황일 수도 있음.

```
// Users/${유저}/.zshrc 가장 윗줄

if [ -f ~/.bash_profile ]; then
  . ~/.bash_profile
fi

```